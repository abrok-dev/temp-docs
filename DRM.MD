Опиши пожалуйста подробно схему защиты DRM. Меня интересует что происходит на каждом шаге: hls js плеер, CDN, S3 хранилище с видео контентом. Интересует защита на базе hls

============================

Отличный вопрос — расскажу всю цепочку детально. Сначала покажу архитектуру схематично, потом разберём каждый шаг.Главная идея всей схемы — **физически разделить зашифрованный контент и ключи**. CDN и S3 хранят и раздают только зашифрованные байты, ключи лежат за отдельным авторизованным API. Скомпрометировать одну часть инфраструктуры недостаточно, чтобы получить чистое видео.

## Этап 1. Подготовка контента (офлайн, до первого зрителя)

Исходное видео проходит конвейер «encoder → packager → uploader»:

1. **Транскодинг.** Исходник режется на несколько битрейтов (ABR-лестница: 240p/480p/720p/1080p и т.д.).
2. **Сегментация.** Каждый битрейт нарезается на короткие сегменты по 2–10 секунд (`.ts` для legacy HLS или `.m4s` для fMP4/CMAF).
3. **Генерация ключа.** На каждый ассет (или даже на каждые N сегментов при rotating keys) генерируется случайный 16-байтовый AES-ключ (Content Encryption Key, CEK) и IV.
4. **Шифрование сегментов.** Пакер шифрует сегменты этим ключом. Есть два режима:
    - `AES-128` — полное шифрование сегмента в CBC-режиме (старый HLS).
    - `SAMPLE-AES` / `SAMPLE-AES-CTR` — шифруются только сэмплы внутри контейнера, заголовки и метаданные остаются в чистом виде. Это то, что используют все настоящие DRM (FairPlay, Widevine, PlayReady через CMAF).
5. **Генерация манифестов.** Пакер пишет master `.m3u8` (список вариантов) и media `.m3u8` для каждого битрейта. В media-плейлисте появляется тег `#EXT-X-KEY`, который говорит плееру, чем и где взять ключ:
   ```
   #EXT-X-KEY:METHOD=AES-128,URI="https://license.example.com/key?asset=abc123",IV=0x9a7d...
   #EXTINF:6.0,
   seg00001.ts
   ```
6. **Разделение по хранилищам:**
    - Зашифрованные сегменты и манифесты → **S3** (обычно приватный бакет, без публичного доступа).
    - Сам ключ CEK → **в БД/KMS на стороне license-сервера**. На S3 ключа нет никогда.

## Этап 2. Воспроизведение (когда зритель нажал Play)

Здесь и работает та схема, что на диаграмме. Пошагово:

**Шаг 0 — авторизация пользователя.** До плеера пользователь логинится в ваш бэкенд и получает session/JWT-токен. Это основа всего DRM: без идентификации никто не сможет получить ключ.

**Шаг 1 — запрос манифеста.** Плеер запрашивает у CDN `https://cdn.example.com/abc123/master.m3u8`. CDN:
- проверяет подписанный URL или signed cookie (CloudFront/Akamai signed URLs, защита от хотлинка);
- отдаёт манифест из кеша, либо подтягивает с S3 origin через приватный канал (OAC/OAI для CloudFront, чтобы бакет был закрыт от прямого доступа).

**Шаг 2 — парсинг манифеста.** hls.js читает `#EXT-X-KEY`, видит метод шифрования, URI ключа и IV. Адаптивный битрейт-селектор выбирает вариант, начинает буферизацию.

**Шаг 3 — запрос ключа.** Плеер делает GET на URI из тега `#EXT-X-KEY`. К этому запросу нужно **прицепить токен авторизации** — иначе вся защита бесполезна. В hls.js это делается через `xhrSetup`:
```js
const hls = new Hls({
  xhrSetup: (xhr, url) => {
    if (url.includes('/key')) {
      xhr.setRequestHeader('Authorization', `Bearer ${userToken}`);
    }
  }
});
```

**Шаг 4 — license-сервер принимает решение.** Он:
1. валидирует токен (подпись, expiry, аудиторию);
2. проверяет права на конкретный ассет (подписка активна? регион разрешён? geo-блок? одновременных сессий не слишком много?);
3. идёт в KMS/БД за CEK для этого ассета;
4. (опционально) логирует факт выдачи — это и есть точка для аналитики и анти-абуза;
5. возвращает 16 байт ключа в теле ответа с правильными CORS-заголовками.

**Шаг 5 — запрос сегментов.** Параллельно с ключом плеер качает сегменты с CDN. CDN отдаёт их из кеша или подтягивает с S3. Сегменты идут к плееру **в зашифрованном виде** — для CDN это просто бинарные блобы, расшифровать он не может.

**Шаг 6 — расшифровка.** hls.js берёт ключ + IV (IV либо из тега, либо вычисляется из media sequence number) и расшифровывает каждый сегмент в памяти браузера через WebCrypto (`SubtleCrypto.decrypt`).

**Шаг 7 — подача в MSE.** Расшифрованные сегменты подаются через Media Source Extensions в `<video>` элемент, браузер их декодирует и проигрывает.

## Уровни защиты — и где границы AES-128 в HLS

Важно понимать: то, что описано выше с `METHOD=AES-128`, это **не полноценный DRM**, а «clear-key» шифрование. Защита держится только на авторизации license-сервера. Если человек один раз получил ключ легально, ничто в браузере не мешает ему дампнуть его из памяти JS, скачать сегменты и расшифровать оффлайн. WebCrypto работает с ключом в открытом виде в JS-окружении.

Поэтому в реальных продакшенах строят пирамиду:

| Уровень | Что защищает | Где ломается |
|---|---|---|
| `AES-128` + signed URL на сегментах | случайных скрейперов | продвинутые пользователи дампят ключ из JS |
| `AES-128` + token-auth на ключе + short TTL + rotating keys | большинство любителей | тот же дамп, но за раз достаётся меньше |
| `SAMPLE-AES` + **FairPlay** (Safari/iOS) | всех в Safari/iOS | только через jailbreak |
| `SAMPLE-AES-CTR` (CMAF) + **Widevine** (Chrome/Edge/Firefox/Android) | всех в Chrome-семействе | требует обхода CDM, который изолирован от JS |
| то же + **Widevine L1** (hardware-backed) | даже от screen-recording защищает (HDCP) | только аппаратный взлом |

Когда задействован настоящий DRM, ключ **никогда не попадает в JS**. Вместо этого:

1. В манифесте указан `URI` не на ключ, а на license-сервер DRM-вендора.
2. Браузер через **EME (Encrypted Media Extensions)** обращается к встроенному **CDM (Content Decryption Module)** — это нативный закрытый модуль (Widevine от Google, FairPlay от Apple).
3. CDM генерирует license challenge (зашифрованный запрос), плеер пересылает его на ваш license-сервер, тот форвардит в DRM-вендора (или сам подписывает, если у вас есть свой Widevine-сервер), получает license response.
4. License response расшифровывается **внутри CDM**, ключ оттуда наружу не выходит. Декодирование тоже происходит в защищённом пути (на L1 — внутри TEE/Secure Enclave процессора).

hls.js поддерживает оба сценария: для `METHOD=AES-128` он всё делает сам через WebCrypto, для `METHOD=SAMPLE-AES` с DRM передаёт управление в EME (нужен fMP4/CMAF, не legacy `.ts`).

## Что делает именно hls.js

Конкретно эта библиотека:

- парсит m3u8, строит ABR-логику и буфер;
- для `AES-128` сама качает ключ, делает дешифровку через WebCrypto и кладёт расшифрованные байты в `SourceBuffer` MSE;
- для `SAMPLE-AES` с DRM использует `emeController`, конфигурируется через опцию `drmSystems` — туда вы прокидываете URL license-сервера, заголовки авторизации, certificate URL (для FairPlay);
- предоставляет хуки `xhrSetup` / `licenseXhrSetup` для добавления токенов в запросы манифеста, сегментов и ключей.

В Safari hls.js часто не нужен вообще — Safari умеет HLS+FairPlay нативно через `<video src="...m3u8">`, и DRM-флоу идёт через нативный EME.

## Типичные ошибки в реализации, на которые стоит обратить внимание

- **Публичный S3-бакет** — даже если URI ключа защищён, сегменты можно скачать напрямую. Закрывайте бакет, ходите через CDN с OAC.
- **Ключ отдаётся без проверки токена** — самая частая дыра. Любой может скачать манифест, увидеть URI ключа и просто запросить его курлом.
- **Долгий TTL signed URL** — даёт окно на массовый scraping.
- **Один ключ на весь контент** — украв его один раз, человек получает доступ ко всей библиотеке. Делайте per-asset ключи, плюс rotating keys для длинных стримов.
- **CORS на license-сервере открыт на `*`** — сторонний сайт сможет дёргать ваш license-эндпоинт.
- **Логи license-сервера без алертинга на аномалии** — не увидите ботов, которые скачивают тысячи ключей за минуту.

Если нужно, могу глубже залезть в любую часть: пример конфига hls.js с Widevine, как разворачивать собственный Widevine license proxy, или как именно делать rotating keys и `#EXT-X-DISCONTINUITY` для смены ключа в стриме.

Меня интересует настоящий  DRM.  Напиши подробнее про EME И CDM

Настоящий DRM устроен принципиально иначе, чем AES-128: ключ вообще не должен попасть в JavaScript. Чтобы это обеспечить, существует двухслойная архитектура — открытый JS-API (EME) и закрытый нативный модуль (CDM), который и держит ключ. Сначала покажу, где проходят границы доверия.## EME — это JS-API, не движок DRM

**Encrypted Media Extensions** — это W3C-стандарт, который добавляет в `HTMLMediaElement` несколько API: `MediaKeys`, `MediaKeySession`, `MediaKeySystemAccess`, `MediaEncryptedEvent`. Всё. Сам по себе EME не умеет ни шифровать, ни расшифровывать — он только формализует, как JavaScript разговаривает с уже установленным в браузере DRM-модулем.

Важно понять, что в EME ваш JS-код выступает **исключительно курьером**. Он пересылает байты туда-сюда между CDM и license-сервером, но **не видит их содержимого** — для него это непрозрачные `Uint8Array`. Это сделано намеренно: даже если ваше веб-приложение скомпрометировано (XSS, malicious extension, что угодно), злоумышленник не сможет извлечь ключ — у него на руках только зашифрованные сообщения.

Ключевые объекты:

- **`MediaKeySystemAccess`** — результат запроса «поддерживает ли браузер такую-то DRM-систему с такими-то параметрами». Возвращается через `navigator.requestMediaKeySystemAccess('com.widevine.alpha', config)`.
- **`MediaKeys`** — экземпляр CDM, привязанный к `<video>` элементу через `setMediaKeys()`.
- **`MediaKeySession`** — одна сессия расшифровки. Внутри неё происходит обмен license-сообщениями. На один контент может быть несколько сессий (например, для смены ключа в процессе).
- **`encrypted` event** — стреляет на `<video>` элементе, когда в потоке встречается зашифрованный сегмент, для которого ещё нет ключа. Несёт `initData` — это сигнал «нужна лицензия».

## CDM — это нативный бинарь, изолированный от всего

**Content Decryption Module** — это закрытый нативный код, написанный вендором DRM. Браузер только хостит его и предоставляет ему доступ к декодеру.

- **Widevine CDM** — поставляется Google, лежит в `libwidevinecdm.so` / `.dll` / `.dylib`. В Chrome обновляется через Component Updater отдельно от браузера.
- **FairPlay** — встроен в WebKit/AVFoundation на устройствах Apple.
- **PlayReady** — встроен в Edge на Windows и в смарт-ТВ.

Где именно исполняется CDM, зависит от уровня защиты — это важно:

| Widevine | Где исполняется | Где живёт ключ | Где декодируется кадр |
|---|---|---|---|
| **L3** | софт в user-space процесса браузера (sandboxed) | в RAM процесса CDM | в обычной видеопамяти |
| **L2** | софт внутри TEE (Trusted Execution Environment) | в TEE | в обычной видеопамяти |
| **L1** | весь криптопайплайн в TEE | в TEE | в защищённой видеопамяти, прямой DMA в дисплей |

В L1 декодированные кадры **физически не появляются в адресном пространстве OS**. Скриншот вернёт чёрный прямоугольник, screen-recording — тоже. На Android L1 — это TrustZone, на iOS — Secure Enclave + защищённый видеопайплайн. По этой же причине Netflix отдаёт 4K только устройствам с L1 — на L3 максимум 720p.

Аналоги: у PlayReady есть «security levels» SL150/SL2000/SL3000, у FairPlay — деление на стандартный и `FairPlay Streaming with HDCP enforcement` через `KeyFormatVersions`.

## Полная последовательность license acquisition

Теперь конкретно, шаг за шагом, что происходит когда плеер встречает зашифрованный сегмент CMAF:

**1. Парсинг initData из PSSH.** Внутри каждого CMAF-сегмента (или в `init.mp4`) есть box `pssh` — Protection System Specific Header. Он содержит:
- UUID DRM-системы (Widevine = `edef8ba9-79d6-4ace-a3c8-27dcd51d21ed`, PlayReady = `9a04f079-9840-4286-ab92-e65be0885f95`, FairPlay = `94ce86fb-07ff-4f43-adb8-93d2fa968ca2`);
- payload — для Widevine это сериализованный protobuf с `key_id`, для PlayReady — XML с LA_URL.

Браузер парсит контейнер, видит pssh, кидает в `<video>` событие `encrypted` с этим `initData`.

**2. Запрос доступа к DRM-системе.** Ещё до сегментов плеер делает:
```js
const access = await navigator.requestMediaKeySystemAccess('com.widevine.alpha', [{
  initDataTypes: ['cenc'],
  videoCapabilities: [{
    contentType: 'video/mp4;codecs="avc1.640028"',
    robustness: 'HW_SECURE_DECODE'  // ← требуем L1
  }],
  audioCapabilities: [{ contentType: 'audio/mp4;codecs="mp4a.40.2"' }]
}]);
const mediaKeys = await access.createMediaKeys();
await video.setMediaKeys(mediaKeys);
```
Здесь `robustness` критично: если запросить `HW_SECURE_DECODE`, а устройство умеет только L3, браузер вернёт `NotSupportedError`, и можно отдать пользователю поток в меньшем разрешении.

**3. Создание сессии и генерация license challenge.** На событие `encrypted`:
```js
video.addEventListener('encrypted', async (e) => {
  const session = mediaKeys.createSession('temporary'); // или 'persistent-license'
  session.addEventListener('message', onLicenseMessage);
  await session.generateRequest(e.initDataType, e.initData);
});
```
Внутри `generateRequest()` CDM делает важную вещь: он формирует **license challenge** — зашифрованный и подписанный своим device-specific приватным ключом запрос, в котором лежит `key_id` и информация об устройстве. Этот challenge — и есть `event.message` в обработчике.

JS-код **не может прочитать содержимое challenge**. Он только видит байты.

**4. Отправка challenge на license-сервер.**
```js
async function onLicenseMessage(e) {
  const response = await fetch(LICENSE_URL, {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${userToken}` },
    body: e.message
  });
  const licenseBytes = new Uint8Array(await response.arrayBuffer());
  await e.target.update(licenseBytes);
}
```

**5. Что делает license-сервер.** Это самая интересная часть, потому что чисто свой license-сервер написать нельзя — нужен Widevine SDK от Google (под NDA) или контракт с провайдером. Варианты:

- **License proxy.** Ваш сервер принимает challenge от клиента, валидирует пользователя/подписку/гео, добавляет policy (срок, разрешения), форвардит в Google Widevine License Server со своим service certificate, получает ответ и отдаёт клиенту. Большинство стартапов делают именно так — через провайдеров вроде BuyDRM, EZDRM, AWS Elemental MediaPackage, Castlabs, Axinom.
- **Own deployment.** Только для крупных платформ (Netflix, YouTube, Disney+). Получаете SDK у Google под коммерческим контрактом, держите Widevine License Server у себя.

Внутри license-сервер:
1. расшифровывает challenge (только Widevine SDK это умеет — там используется RSA-ключ Google);
2. достаёт `key_id`, проверяет, что у этого пользователя есть права на этот ассет;
3. достаёт CEK для этого `key_id` из своего key store;
4. формирует **license** — это не голый ключ, а структура с policy (см. ниже);
5. шифрует и подписывает license session-ключом, который CDM умеет расшифровать;
6. отдаёт байты обратно.

**6. Что лежит в самой license.** Помимо CEK, license несёт:
- `license_duration_seconds` — сколько ключ живёт после выдачи (часто 1–24 часа);
- `playback_duration_seconds` — сколько секунд видео можно проиграть с этого ключа;
- `rental_duration_seconds` — TTL после первого Play;
- `renewal_url` — куда плеер должен сходить за продлением;
- `policy.can_persist` — можно ли сохранять для оффлайн-просмотра;
- `hdcp_version` — минимальная требуемая версия HDCP на выходном порту (1.x для FullHD, 2.2 для 4K);
- `required_output_protection` — нужно ли блокировать вывод на незащищённый дисплей.

Поэтому DRM — это не «ключ есть или нет», а целая система прав, которая едет вместе с контентом.

**7. CDM обрабатывает license.** `session.update(licenseBytes)` передаёт license внутрь CDM. CDM:
- проверяет подпись (только настоящий license-сервер с правильным сертификатом может выдать валидную license);
- расшифровывает CEK;
- сохраняет его в защищённой памяти (TEE для L1/L2, sandboxed RAM для L3);
- запоминает policy.

**8. Стрим начинает играть.** Браузер кормит зашифрованные сегменты в декодер. CDM перехватывает поток между декодером и pipeline, расшифровывает сэмплы (`SAMPLE-AES-CTR` — это AES-CTR на отдельных NAL-units, а не на всём контейнере), декодер декодирует. На L1 расшифровка и декодирование вообще проходят внутри TEE, а кадры идут прямым DMA в видеопамять с защитой от чтения.

**9. License renewal или конец сессии.** Когда `playback_duration` истекает, CDM просит новый license challenge — цикл повторяется. На `session.close()` ключ из CDM стирается.

## CMAF и стратегия Multi-DRM

Раньше для каждой DRM-системы делали отдельный контент: для Apple — HLS с FairPlay (SAMPLE-AES), для остальных — DASH с Widevine/PlayReady (CENC). Это удваивало storage и стоимость CDN.

**CMAF (Common Media Application Format)** это решает: один и тот же fMP4-файл с одним и тем же шифрованием (`cbcs` — AES-CBC с pattern encryption) понимают и FairPlay, и Widevine, и PlayReady. Отличаются только PSSH-боксы (по одному на каждую DRM-систему) и манифесты. То есть:

- один набор сегментов на S3;
- два манифеста — `.m3u8` (для Safari/iOS, ссылается на FairPlay license URL) и `.mpd` (для всех остальных, через DASH);
- три license-сервера (FairPlay, Widevine, PlayReady) — обычно один провайдер закрывает всё сразу.

Плеер определяет, какая DRM-система доступна, и забирает соответствующий manifest. hls.js работает с HLS+fMP4 ветвью; shaka-player умеет обе ветви.

## hls.js с настоящим DRM

Для Widevine через HLS+fMP4 конфиг выглядит так:

```js
const hls = new Hls({
  drmSystems: {
    'com.widevine.alpha': {
      licenseUrl: 'https://license.example.com/widevine',
      serverCertificateUrl: 'https://license.example.com/widevine/cert'
    },
    'com.apple.fps': {
      licenseUrl: 'https://license.example.com/fairplay',
      serverCertificateUrl: 'https://license.example.com/fairplay/cert'
    }
  },
  licenseXhrSetup: (xhr, url) => {
    xhr.setRequestHeader('Authorization', `Bearer ${userToken}`);
    xhr.setRequestHeader('X-Asset-Id', assetId);
  },
  emeEnabled: true,
  drmSystemOptions: {
    audioRobustness: 'SW_SECURE_CRYPTO',
    videoRobustness: 'HW_SECURE_DECODE'  // L1
  }
});
hls.attachMedia(video);
hls.loadSource('https://cdn.example.com/asset/master.m3u8');
```

Под капотом hls.js делает всё, что я описал в шагах 2–8: создаёт `MediaKeys`, слушает `encrypted`, форвардит сообщения через `licenseXhrSetup` на ваш сервер. Ваша работа на бэкенде — только аутентификация и форвардинг на DRM-провайдера.

## Что в этой схеме можно сломать

Это полезно знать, чтобы понимать пределы защиты:

- **JS-уровень — нельзя.** Ни XSS, ни modified browser, ни devtools не помогут получить CEK. Он никогда не покидает CDM.
- **CDM-уровень — крайне сложно.** CDM подписан вендором, обновляется автоматически. Известные дыры быстро патчатся. Реверс-инжиниринг Widevine L3 в прошлом случался (несколько публичных эксплойтов 2019–2023), Google отзывал скомпрометированные ключи через CRL.
- **L1 — нужен hardware exploit.** Это уровень «нужно сломать TrustZone/Secure Enclave», что редко и дорого.
- **Аналоговый выход / экранная запись.** На L1 заблокировано HDCP, на L3 — нет. Поэтому L3 в принципе уязвим к screen-recording: дамп декодированного фреймбуфера. Никакая DRM это полностью не закрывает, кроме отказа выдавать высокое разрешение на L3 (как делает Netflix).
- **Атака на license-сервер.** Если ваш auth кривой и любой пользователь может выпросить license для чужого ассета — DRM не поможет. Это самая частая точка отказа в продакшене.

Если хотите, могу разобрать конкретный сценарий: как развернуть Widevine license proxy на AWS, что именно подписывает service certificate, как делать persistent licenses для оффлайн-просмотра, или как устроен PSSH-парсинг внутри CMAF.

=====================

Я правильно понимаю что для интеграции с DRM нужно переводить hls с сегментов .ts на какие-то другие?

====================

Да, абсолютно правильно — и это одна из главных причин, почему миграция на настоящий DRM это не просто «добавить пару опций в плеер». Давайте разберём почему.

## Короткий ответ

Для настоящего DRM нужен **fMP4 (fragmented MP4, `.m4s`)** вместо `.ts`. Это требование не hls.js, а самих DRM-систем — `.ts` контейнер в принципе несовместим с EME/CDM в Widevine и PlayReady. Apple FairPlay умеет работать с `.ts` через SAMPLE-AES, но это legacy-путь, который Apple сам не рекомендует с 2016 года.

## Почему `.ts` не подходит

MPEG-TS — это контейнер из 1990-х, придуманный для спутникового вещания. Он режет всё на 188-байтовые пакеты с собственными заголовками, поверх которых уже лежат NAL-units видео и аудио-фреймы.

Проблема в том, что **стандарт CENC (Common Encryption, ISO/IEC 23001-7)**, на котором построены Widevine и PlayReady, описывает шифрование **только для ISO BMFF (MP4)**. Он определяет, как в `moov` и `moof` боксы кладутся `sinf`, `tenc`, `senc` — структуры с информацией о шифровании каждого сэмпла. В MPEG-TS таких структур не существует и не может существовать.

EME в Chrome/Edge/Firefox реализовано так, что CDM ожидает на вход именно ISO BMFF-сегменты с CENC-метаданными. Передать туда `.ts` физически нечем — Media Source Extensions для Widevine принимают только `video/mp4` MIME-type, не `video/mp2t`.

## Что именно меняется в пайплайне

**Контейнер сегментов.** `.ts` → `.m4s` (или просто `.mp4`). Это fragmented MP4 — тот же MP4, но порезанный на независимо декодируемые куски с собственными `moof`+`mdat` боксами.

**Init-сегмент появляется.** В `.ts` каждый сегмент самодостаточен — внутри есть PAT/PMT таблицы и SPS/PPS параметры кодека. В fMP4 эта метаинформация выносится в отдельный `init.mp4` (он же `initialization segment`), который плеер качает один раз. Остальные сегменты содержат только данные кадров.

**Манифест меняется.** В media-плейлисте появляется тег `#EXT-X-MAP`:
```
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-TARGETDURATION:6
#EXT-X-MAP:URI="init.mp4"
#EXT-X-KEY:METHOD=SAMPLE-AES,KEYFORMAT="urn:uuid:edef8ba9-79d6-4ace-a3c8-27dcd51d21ed",KEYFORMATVERSIONS="1",URI="data:text/plain;base64,AAAA..."
#EXTINF:6.0,
seg00001.m4s
#EXTINF:6.0,
seg00002.m4s
```
Обратите внимание на несколько важных изменений в `#EXT-X-KEY` по сравнению с AES-128:
- `METHOD=SAMPLE-AES` (или `SAMPLE-AES-CTR` для CENC `cenc`-схемы, или просто отсутствует scheme-указание для `cbcs`);
- `KEYFORMAT` указывает UUID DRM-системы — это сигнал плееру «иди в EME, а не в WebCrypto»;
- `URI` теперь часто содержит **base64-закодированный PSSH-бокс** прямо в data URI, а не ссылку на ключ. Сам license URL зашит в конфиг плеера (или в PSSH).

Минимальная версия HLS для fMP4 — `#EXT-X-VERSION:6`, для CENC-совместимого шифрования — `:7`.

**Схема шифрования меняется.** В CENC есть две схемы:
- `cenc` — AES-CTR. Поддерживается Widevine и PlayReady, но **не** FairPlay.
- `cbcs` — AES-CBC с pattern encryption (шифруется не весь сэмпл, а каждый N-ный блок). Поддерживается **всеми тремя** (Widevine с 2018, PlayReady SL2000+, FairPlay изначально).

Для multi-DRM единственный разумный выбор сегодня — **`cbcs`**. Это позволяет иметь один набор сегментов на S3 для всех платформ. Если вы выберете `cenc`, придётся хранить отдельный набор для Apple-устройств.

**Packager меняется.** Тот скрипт/инструмент, что у вас сейчас режет видео, скорее всего использует ffmpeg для генерации `.ts`. Для fMP4+CENC нужен полноценный packager:
- **Shaka Packager** (open source от Google) — стандарт де-факто, поддерживает CMAF, CENC, multi-DRM из коробки;
- **Bento4** (`mp4encrypt`, `mp4dash`) — старый, но рабочий;
- **AWS Elemental MediaConvert** или **MediaPackage** — если вы в AWS экосистеме и хотите managed-решение;
- **Bitmovin Encoder**, **Mux Video**, **api.video** — SaaS-варианты.

Пример команды Shaka Packager для CMAF + cbcs:
```bash
packager \
  in=input_1080p.mp4,stream=video,init_segment=v1080/init.mp4,segment_template=v1080/$Number$.m4s,playlist_name=v1080.m3u8 \
  in=input_audio.mp4,stream=audio,init_segment=a/init.mp4,segment_template=a/$Number$.m4s,playlist_name=a.m3u8 \
  --protection_scheme cbcs \
  --enable_raw_key_encryption \
  --keys label=SD:key_id=abc...:key=def... \
  --hls_master_playlist_output master.m3u8 \
  --hls_playlist_type VOD
```

В реальности `--enable_raw_key_encryption` заменяется на интеграцию с key provisioning сервером вашего DRM-провайдера (через `--enable_widevine_encryption` + `--key_server_url`), чтобы ключи генерировал и хранил он, а не packager.

## CMAF — это и есть финальная цель

Раз уж вы всё равно переходите на fMP4, имеет смысл сразу делать **CMAF**. Это спецификация (ISO/IEC 23000-19) поверх fMP4, которая фиксирует: одинаковые сегменты, одинаковая схема шифрования (`cbcs`), одинаковые init-сегменты — но два манифеста (`.m3u8` для HLS, `.mpd` для DASH).

Что это даёт практически:

- **Один набор файлов на S3.** Один `init.mp4`, одинаковые `.m4s` сегменты. Раньше для Apple и для остальных были разные наборы — это удваивало хранилище и пробивало кеш CDN дважды.
- **Один pipeline транскодинга.** Packager выдаёт обе ветви за один проход.
- **Low-latency HLS становится возможным** (CMAF chunks вместо целых сегментов).
- **Уменьшается стоимость CDN** — выше hit-rate, потому что один и тот же сегмент могут запрашивать и Safari-зрители, и Chrome-зрители.

## Что менять в hls.js

Удивительно мало. hls.js понимает fMP4 нативно с версии ~1.0 (фактически с 0.12). Если вы сейчас используете дефолтную конфигурацию с `.ts`, переход на `.m4s` сегменты в манифесте просто заработает — без изменений кода. Дополнительно подключаете `drmSystems` (как в предыдущем сообщении) и всё.

В Safari (нативный HLS) переход на fMP4 тоже работает начиная с Safari 11 (2017). Старые Safari, которые умеют только `.ts`, на 2025 год это меньше доли процента трафика.

## План миграции, если коротко

1. Поднять Shaka Packager (или взять managed-сервис) рядом с текущим пайплайном.
2. Перепаковать каталог в CMAF (`.m4s` + `init.mp4`) с шифрованием `cbcs`. Старые `.ts` пока оставить.
3. Подключить DRM-провайдера (BuyDRM, EZDRM, AWS MediaPackage, Axinom) для FairPlay/Widevine/PlayReady лицензий.
4. Обновить генерацию манифестов: новый `#EXT-X-MAP`, новый `#EXT-X-KEY` с правильными KEYFORMAT, новые URI сегментов.
5. Включить `drmSystems` в hls.js конфиге, добавить `licenseXhrSetup` с токеном пользователя.
6. Раскатывать постепенно: процент трафика на новый pipeline, мониторить ошибки (`MEDIA_KEYERR_*`, `licenseError` events).
7. Когда всё стабильно — выпиливать старый `.ts` pipeline.

Самые частые грабли при миграции:

- **Несовпадение `key_id` между packager и license-сервером.** Packager шифрует ключом X с key_id Y, license-сервер при запросе по key_id Y отдаёт ключ Z. Видео не играется. Решается строгой синхронизацией через key provisioning API провайдера.
- **CORS на license-сервере.** Запрос идёт от браузера, нужен правильный `Access-Control-Allow-Origin`. На FairPlay ещё нужен `Access-Control-Expose-Headers: Content-Type`.
- **Service certificate для Widevine не отдаётся или отдаётся не вовремя.** Без него Widevine шлёт license challenge в открытом виде с device ID — это privacy-нарушение, и Chrome ругается.
- **`cbcs` vs `cenc`.** Если случайно зашифровали `cenc`, FairPlay просто не сыграет. Перешифровывать весь каталог — больно.
- **Аудио тоже надо шифровать.** Часто забывают. Полу-зашифрованный поток (видео под DRM, аудио в открытую) — это и не защита, и источник странных багов в плеере.

Если хотите, могу подробнее показать конфиг Shaka Packager для multi-DRM, или то, как устроен PSSH-бокс изнутри и почему он содержит разные данные для Widevine и PlayReady в одном файле.

====================

Можно ли интегрировать полноценную DRM систему с wowza?


====================

Да, можно — и Wowza это одна из исторически популярных платформ именно для этой задачи. Но прежде чем погружаться в детали, дам важный контекст: давайте я проверю актуальное состояние продукта, потому что Wowza за последние пару лет сильно поменялась.Да, можно — Wowza исторически одна из первых стриминг-платформ, где DRM был встроен на уровне ядра. Но есть важные нюансы и несколько серьёзных ограничений, о которых лучше знать заранее.

## Два разных продукта Wowza

Сначала нужно понять, о каком Wowza идёт речь — это два разных пути с разной DRM-историей:

**Wowza Streaming Engine (WSE)** — self-hosted сервер, который вы ставите сами на свой сервер/VM. Все интеграции делаются через модули (Java-классы) и правки `Application.xml`. Это «классический» Wowza.

**Wowza Video** (бывший Wowza Streaming Cloud) — managed SaaS. DRM-конфигурация делается через REST API, без доступа к серверу.

Подход к DRM в них отличается, и поддерживаемые провайдеры тоже разные.

## Кто отвечает за DRM

Сам Wowza **не выдаёт лицензии и не хранит ключи**. Он выполняет роль packager'а: получает ключи от внешнего key-сервера и шифрует ими стрим в реальном времени. Wowza DRM получает ключи шифрования с key exchange сервера DRM-системы и кодирует поток на лету для всех типов устройств воспроизведения.

Лицензии (license server) и хранение ключей — это всегда отдельный сервис от DRM-провайдера. Wowza официально интегрирован с несколькими:

- **EZDRM** — самый дешёвый и популярный для small/mid игроков, поддерживает FairPlay + Universal (Widevine/PlayReady)
- **BuyDRM** (KeyOS MultiPack) — отдельный платный модуль от BuyDRM, защищающий HLS и MPEG-DASH live и VOD потоки с помощью Apple FairPlay, Microsoft PlayReady и Google Widevine
- **castLabs DRMtoday**
- **Verimatrix VCAS** — но это поддерживает HLS playback с ViewRight клиентами на iOS, Android, PC и set-top box, то есть требует их кастомного плеера, не подходит для веба
- **PallyCon / DoveRunner** — корейский провайдер с поддержкой WisePlay (для Huawei)
- **Любой свой через Wowza DRM API** — открытый Java API для написания своего модуля

## Архитектура: как это работает в WSE

Поток данных при использовании, например, EZDRM Universal:

1. Live-источник (RTMP/SRT) или VOD-файл попадает в Wowza application.
2. В `Application.xml` подключён DRM-модуль (`cupertinoencryptioninfo` для HLS/FairPlay, `mpegdashencryptioninfo` для DASH/CENC).
3. Модуль идёт на key-сервер провайдера (например, `wvm.ezdrm.com`) с `content_id`, получает обратно `key_id` + `content_key` + PSSH-данные.
4. Wowza на лету пакует поток в fMP4-сегменты и шифрует их этими ключами.
5. Манифесты `.m3u8` / `.mpd` Wowza генерирует динамически с правильными `EXT-X-KEY` (для HLS) или `ContentProtection` элементами (для DASH), включая PSSH и license URL.
6. Плеер получает манифест → отправляет license challenge → license-сервер провайдера → CDM получает лицензию → расшифровка.

Конфиг через REST API JWPlayer/Vualto выглядит примерно так — заметьте, что ключи для разных DRM можно хранить в одном keyfile:

`{ "cenc": { "keyid": "...", "contentkey": "..." }, "playready": { "laurl": "...", "checksum": "..." }, "widevine": { "psshdata": "..." }, "fairplay": { "key": "...", "iv": "...", "laurl": "skd://..." } }`

## Критические ограничения, о которых нужно знать

Это часть, ради которой стоило идти искать актуальную доку. Wowza накопила несколько серьёзных архитектурных ограничений по CMAF, которые меняют дизайн системы:

**1. Нет CMAF для VOD.** Wowza не поддерживает CMAF packaging для VoD на текущий момент. Если у вас VOD-сценарий — придётся делать отдельные fMP4-пакеты для HLS и для DASH. То самое CMAF-преимущество «один набор файлов на все платформы», о котором мы говорили в прошлом сообщении, для VOD на Wowza не получится.

**2. Нет CBCS для CMAF.** Wowza Streaming Engine не поддерживает CBCS режим шифрования для CMAF packaging на текущий момент. Поэтому вы не можете использовать Wowza CMAF packaging для FairPlay, который требует CBCS режим.

Это очень болезненное ограничение. Практическое следствие: для генерации CMAF-CENC live стрима с PlayReady и Widevine. Если вы также хотите обслуживать Apple устройства, вам нужно настроить HLS стрим для FairPlay в отдельном Wowza приложении.

То есть для multi-DRM на Wowza вы получаете **два отдельных pipeline**:
- одно приложение генерирует CMAF/CENC (`cenc`-схема) для Widevine + PlayReady;
- второе приложение генерирует классический HLS с SAMPLE-AES для FairPlay.

Это удваивает нагрузку на CPU, удваивает трафик с origin на CDN, и кеш CDN не шарится между Apple и не-Apple зрителями. Серьёзный минус по сравнению с настоящим CMAF-pipeline.

**3. Жёсткая привязка к Java-модулям.** Если нужного провайдера нет в стандартном списке — придётся писать свой DRM-модуль на Java через Wowza DRM API. Это рабочий путь, но требует Java-разработки и знания внутренностей WSE.

## Wowza Video (cloud) — проще, но меньше выбора

В managed-облаке всё сильно проще, но и опций меньше. На сегодня поддерживается практически только EZDRM:

- EZDRM FairPlay Streaming — поддерживает HLS playback для контента на Apple устройствах с нативной поддержкой HTML5 плеера в macOS Safari браузерах или Safari 11.3 на iOS. EZDRM Universal — поддерживает MPEG-DASH playback для устройств Google Widevine и Microsoft PlayReady с связанным CENC ключом.
- Настройка через REST API, без правки конфигов.
- Вы можете реализовать DRM для Apple (FairPlay) и Widevine/PlayReady по отдельности, в большинстве случаев захотите выполнить обе задачи, чтобы убедиться, что поток защищён на максимальном количестве устройств и платформ.

То есть та же проблема — два отдельных pipeline, FairPlay отдельно от Widevine/PlayReady.

## Когда Wowza имеет смысл, а когда нет

**Wowza хорошо подходит, если:**
- У вас уже есть Wowza-инфраструктура и команда, которая её знает.
- Основной use-case — **live стриминг** (CMAF live с CENC у них работает нормально).
- Вы используете один из «дружественных» источников: RTMP, SRT, RTSP — Wowza их нативно понимает.
- Готовы к двум параллельным pipeline для FairPlay vs остальные.

**Wowza плохо подходит, если:**
- Основной use-case — **VOD-каталог** с большим количеством файлов. Здесь Shaka Packager или AWS Elemental MediaConvert + MediaPackage дадут полноценный CMAF, единый набор файлов, лучшую экономику CDN и меньшую стоимость хранилища.
- Вы хотите low-latency CMAF (LL-HLS / LL-DASH) с DRM — Wowza здесь сильно отстал от индустрии.
- У вас уже есть AWS-стэк — там MediaPackage + MediaTailor + SPEKE интегрированы лучше, без Java-модулей.

## Альтернативы Wowza для DRM-pipeline

Раз уж речь зашла, давайте честно: если DRM — это основная причина выбирать инструмент, Wowza сегодня редко лучшее решение. Современные альтернативы:

- **AWS Elemental MediaPackage + SPEKE** — managed packaging с встроенным DRM-провизионингом через стандартный SPEKE-протокол. Поддерживает CMAF с CBCS из коробки, multi-DRM в одном пакете.
- **Shaka Packager** (опенсорс от Google) — для VOD, полный CMAF/cbcs/multi-DRM, бесплатный.
- **Bitmovin Encoder** — managed VOD/Live transcoding с DRM-интеграциями.
- **Mux Video** — SaaS специально для видео, DRM включается флагом.
- **Castlabs** — комплексное решение packaging + DRM в одном пакете.

Если у вас live + большой каталог + Apple — связка Shaka Packager (для VOD) + что-то типа AWS MediaLive (для live) обычно даёт лучший результат, чем Wowza, при сопоставимой или меньшей цене.

Если уточните ваш сценарий (live vs VOD, объём каталога, есть ли уже инфраструктура, какие платформы зрителей) — могу более прицельно сказать, есть ли в вашем случае смысл идти через Wowza или сразу собирать на чём-то более современном.



========================

Я правильно понимаю что вместо wowza можно просто класть заранее все сегменты m4s в s3 и рядом класть плейлист со списком качеств?

=======================

Да, абсолютно правильно — и это, по сути, **стандартный подход для VOD сегодня**. Wowza (и любой другой стриминг-сервер) для VOD-сценария часто избыточен. Давайте разберём детально, что это значит и где границы этой схемы.

## Концепция: «origin как файловый сервер»

Идея в том, что HLS и DASH по дизайну — это **просто статические файлы**. Манифест `.m3u8` — текстовый файл со списком URL. Сегменты `.m4s` — бинарные файлы. Плеер делает обычные HTTP GET запросы. Никакой стриминг-сервер для отдачи не нужен — нужен только HTTP-сервер, который умеет отдавать байты. S3 для этого идеален.

Весь pipeline выглядит так:

1. **Один раз офлайн:** взяли исходник → транскодировали в несколько битрейтов → запаковали в CMAF + зашифровали → загрузили всё в S3.
2. **При просмотре:** CDN (CloudFront) проксирует запросы плеера к S3. Параллельно плеер ходит за лицензией на отдельный license-сервер.

Никакого Wowza, никакого live-сервера, никакого «origin» в традиционном смысле. S3 **и есть** origin.

## Структура файлов в S3

Типичный layout для одного ассета:

```
s3://my-video-bucket/assets/movie-abc123/
├── master.m3u8                    # HLS master playlist (список качеств)
├── manifest.mpd                   # DASH manifest (для не-Apple)
├── video/
│   ├── 240p/
│   │   ├── init.mp4               # init-сегмент
│   │   ├── seg-00001.m4s
│   │   ├── seg-00002.m4s
│   │   └── ...
│   ├── 480p/
│   │   ├── init.mp4
│   │   └── seg-*.m4s
│   ├── 720p/
│   └── 1080p/
├── audio/
│   ├── en/
│   │   ├── init.mp4
│   │   └── seg-*.m4s
│   └── ru/
└── subtitles/
    ├── en.vtt
    └── ru.vtt
```

Master playlist (`master.m3u8`) — это просто текст со списком вариантов:

```
#EXTM3U
#EXT-X-VERSION:7

#EXT-X-STREAM-INF:BANDWIDTH=400000,RESOLUTION=426x240,CODECS="avc1.42c015,mp4a.40.2"
video/240p/playlist.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=1200000,RESOLUTION=854x480,CODECS="avc1.4d401f,mp4a.40.2"
video/480p/playlist.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=3000000,RESOLUTION=1280x720,CODECS="avc1.4d401f,mp4a.40.2"
video/720p/playlist.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=6000000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2"
video/1080p/playlist.m3u8
```

А media playlist для конкретного качества:

```
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-TARGETDURATION:6
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-MAP:URI="init.mp4"
#EXT-X-KEY:METHOD=SAMPLE-AES,KEYFORMAT="com.apple.streamingkeydelivery",URI="skd://license.example.com/fairplay?asset=movie-abc123"
#EXTINF:6.0,
seg-00001.m4s
#EXTINF:6.0,
seg-00002.m4s
...
#EXT-X-ENDLIST
```

Plus адекватный `manifest.mpd` для DASH/Widevine/PlayReady, который ссылается на **те же самые** `init.mp4` и `seg-*.m4s` файлы (если используете CMAF с `cbcs` шифрованием).

## Что нужно офлайн один раз для каждого ассета

Это весь pipeline транскодинга/упаковки/шифрования. Можно сделать на одной машине с Shaka Packager + ffmpeg:

```bash
# 1. Транскодинг в несколько битрейтов
ffmpeg -i input.mov \
  -c:v libx264 -b:v 400k -s 426x240 -profile:v baseline output_240p.mp4 \
  -c:v libx264 -b:v 1200k -s 854x480 -profile:v main output_480p.mp4 \
  -c:v libx264 -b:v 3000k -s 1280x720 -profile:v main output_720p.mp4 \
  -c:v libx264 -b:v 6000k -s 1920x1080 -profile:v high output_1080p.mp4

# 2. Получили ключ от DRM-провайдера (EZDRM/BuyDRM/etc)
# Допустим, key_id = abc123..., content_key = def456...

# 3. Packaging + шифрование за один проход
packager \
  in=output_240p.mp4,stream=video,init_segment=video/240p/init.mp4,segment_template=video/240p/seg-$Number$.m4s,playlist_name=video/240p/playlist.m3u8 \
  in=output_480p.mp4,stream=video,init_segment=video/480p/init.mp4,segment_template=video/480p/seg-$Number$.m4s,playlist_name=video/480p/playlist.m3u8 \
  in=output_720p.mp4,stream=video,init_segment=video/720p/init.mp4,segment_template=video/720p/seg-$Number$.m4s,playlist_name=video/720p/playlist.m3u8 \
  in=output_1080p.mp4,stream=video,init_segment=video/1080p/init.mp4,segment_template=video/1080p/seg-$Number$.m4s,playlist_name=video/1080p/playlist.m3u8 \
  in=output_audio.mp4,stream=audio,init_segment=audio/init.mp4,segment_template=audio/seg-$Number$.m4s,playlist_name=audio/playlist.m3u8 \
  --protection_scheme cbcs \
  --enable_widevine_encryption \
  --key_server_url https://license.uat.widevine.com/cenc/getcontentkey/widevine_test \
  --content_id $(echo -n "movie-abc123" | xxd -p) \
  --signer widevine_test \
  --aes_signing_key ... \
  --aes_signing_iv ... \
  --hls_master_playlist_output master.m3u8 \
  --mpd_output manifest.mpd \
  --hls_playlist_type VOD

# 4. Загружаем всё в S3
aws s3 sync ./output s3://my-video-bucket/assets/movie-abc123/
```

Всё. После этого ассет готов к просмотру.

## Что нужно онлайн (runtime)

Здесь работает только три вещи, и ни одна не похожа на стриминг-сервер:

**S3 bucket** — приватный (важно, public категорически нельзя), хранит файлы.

**CloudFront** (или любой CDN) — настроен с Origin Access Control на этот bucket, кеширует сегменты, отдаёт клиентам. Опционально — signed URLs или signed cookies для дополнительной защиты от хотлинка.

**License-сервер** — отдельный сервис (обычно от DRM-провайдера + ваш auth proxy перед ним). Никак не связан с S3.

И всё. Никаких Java-приложений, никакого процесса, который что-то «стримит». Файлы лежат и ждут запросов.

## Где границы этой схемы

Здесь важно понимать, что это решение **только для VOD**. И есть несколько подводных камней:

**1. Live стриминг — не работает.** Live по определению требует процесса, который принимает входящий RTMP/SRT/WHIP поток, режет на сегменты, шифрует и пишет в S3 в реальном времени. Это и есть работа Wowza / AWS MediaLive / nimble streamer / OvenMediaEngine. Голый S3 + CloudFront тут бессильны — некому генерировать новые сегменты.

**2. Server-side ad insertion (SSAI) — не работает.** Если нужна персонализированная вставка рекламы в стрим (как Hulu/YouTube TV), это требует динамической манипуляции манифестом на лету. Голый S3 отдаёт статический файл всем одинаково. Решается через AWS MediaTailor или аналоги — но это уже не «просто S3».

**3. Per-user уникальные URL/токены в манифесте — не работает «искаропки».** Если хотите вшивать в манифест user-specific токен (для трекинга, для signed URL на каждый сегмент), нужен слой, который генерирует манифест динамически. Решается Lambda@Edge или CloudFront Functions, которые генерят/модифицируют манифест per-request. Сегменты при этом всё равно остаются статикой.

**4. Адаптация под устройство — не работает.** Если хотите отдавать разное качество разным устройствам (мобильным — без 4K, например), это тоже требует динамической генерации манифеста.

**5. Геоблокировка** — решается на уровне CloudFront (geo restrictions) и license-сервера (выдавать ли лицензию пользователю из этой страны), а не на уровне S3.

**6. DRM provisioning всё равно нужен.** S3 хранит зашифрованные сегменты, но кто-то должен был один раз получить ключи от DRM-провайдера и зашифровать ими файлы. И при просмотре кто-то должен выдавать лицензии. Эти «кто-то» — это либо DRM-провайдер (EZDRM, BuyDRM), либо вы пишете свой license proxy. От этого не убежать.

## Безопасность: что нужно настроить правильно

Это критично, потому что неправильно настроенная схема S3+CDN — самая частая дыра в DRM-сетапах:

**S3 bucket приватный.** Никаких public-read политик. Доступ только через CloudFront OAC (Origin Access Control). Иначе любой скрапер скачает всё напрямую с `bucket-name.s3.amazonaws.com`.

**CloudFront с signed URLs или signed cookies.** Это защищает от хотлинка манифеста и сегментов с других сайтов. Без этого любой, кто получил URL манифеста (например, через `view-source` страницы), может его шерить. TTL подписи — короткий (15-60 минут обычно).

**CORS правильный.** На CloudFront должны быть выставлены CORS-заголовки для манифестов и сегментов, иначе hls.js не сможет их прочитать в браузере. Обычно `Access-Control-Allow-Origin: https://your-app.com`.

**License-сервер с авторизацией.** Это самое важное. License endpoint **должен** проверять токен пользователя перед выдачей лицензии. Если этого нет — все остальные защиты бесполезны.

**Range requests включены.** Плеер часто делает range requests на сегменты для byte-range мода. CloudFront это поддерживает по умолчанию, но если стоит какой-то прокси перед ним — проверьте.

## Когда такая схема — лучший выбор

Эта схема (S3 + CloudFront + статический CMAF + DRM-провайдер) — это **референс-архитектура для VOD-каталога**. Так делают Netflix, Disney+, HBO, большинство OTT-сервисов в продакшене. Преимущества над Wowza:

- **Цена.** S3 стоит копейки за хранение, CloudFront — за трафик. Нет EC2/Wowza лицензий, нет «всегда работающего» сервера.
- **Масштабируемость.** CloudFront автоматически держит миллионы зрителей. Wowza upstream бы пришлось разворачивать в кластер.
- **Надёжность.** S3 — 99.99% availability. Никаких процессов, которые могут упасть.
- **Простота.** Меньше движущихся частей = меньше точек отказа.
- **Cache-эффективность.** Статичные файлы кешируются идеально, hit rate близок к 100%.
- **Полноценный CMAF.** В отличие от Wowza, Shaka Packager делает CMAF+cbcs для VOD нормально.

Минусы — только если у вас live или нужна dynamic manifest manipulation.

## Итоговая архитектура

То есть для VOD с DRM ваш минимальный сетап выглядит так:

- **Один раз для каждого ассета:** Shaka Packager на любой VM (или в Lambda/ECS task) делает транскодинг + упаковку + шифрование + заливку в S3. Можно автоматизировать через S3 trigger: загрузили исходник → запустилась обработка → результат в готовом бакете.
- **S3 bucket** — приватный, хранит зашифрованные CMAF файлы.
- **CloudFront** — приватный origin к S3 через OAC, signed cookies для авторизованных пользователей.
- **License-сервер** — например, EZDRM (за $0.005-0.01 за лицензию) или свой proxy перед ним, с авторизацией пользователя.
- **hls.js / shaka-player** на фронте, конфиг с `drmSystems` и `licenseXhrSetup`.

Никакого Wowza, никакого «origin сервера». Файлы и CDN.

Если хотите — могу показать, как организовать pipeline обработки на AWS (S3 trigger → ECS Fargate с Shaka Packager → готовый ассет), или детально расписать настройку CloudFront OAC + signed cookies для этого сценария.

================================================

Я не знаю получится ли у тебя но можешь пожалуйста набросать план-схему по внедрению DRM в стриминговый сервис для меня. 1) Нужно сразу брать "взрослые" и "серьезные" инструменты а не ограничиваться костылями и полумерами, т.к. без этого проект не сможет нормально вырасти (если у нас будут воровать контент пираты то нам не будут давать контент). 2) Посмотреть какие есть вендоры которые подходят нам. Скорее всего головная компания с каким-то уже заключила договор. 3) Проинтегрироваться хоть в каком-то виде с с сервером лицензий. 4) Переехать с elemental transcoder на новый транскодер (задача в процессе фоновом). 5) Доработать новый транскодер добавив шифрование по ключам из license сервера. + Нужно переехать на новый протокол с m4s сегментами для поддержки multi-DRM. 6) Протестить нормально связку license server - transcoder - player . 7) Выкатить решение после тестирования в прод, оставив при этом обратную совместимость со старыми видео и контента без лицензий с wowza. Нужно также подумать что старые плееры для нового лицензированного контента работать не будут. Вроде как доработок на стороне плеера очень мало.

===============================================

Отлично, план у вас структурно правильный — видно, что вы уже понимаете, куда идёте. Давайте я его соберу в полноценную дорожную карту, добавлю важные детали, которые часто упускают, и распишу риски по этапам.

Сначала — визуальная схема целевой архитектуры, чтобы было от чего отталкиваться:Теперь развёрнутый план. Я переставил порядок этапов из вашего списка — расскажу почему: ваш пункт 4 (выбор/допиливание нового транскодера) и пункт 5 (шифрование) с практической стороны зависят от пункта 2 (выбор DRM-вендора). Без понимания, что за DRM используется, нельзя осмысленно выбирать packager. Поэтому делать надо так: сначала вендор, потом транскодер.

## Этап 0. Подготовительная работа (1–2 недели)

Это важный этап, который часто пропускают, и потом возвращаются к нему болезненно.

**Соберите требования с правообладателей.** Это критично, потому что разные студии требуют разного. Типичные требования из контрактов с major studios:

- минимум L1 (hardware-backed) для 4K, L3 разрешён только до 720p или 1080p
- HDCP 2.2 обязателен для UHD
- персистентные ключи (offline downloads) — только если поддерживаете revocation
- ограничения на одновременные сессии (concurrent stream limit)
- forensic watermarking для премиум-контента
- geo-restrictions
- output protection (запрет на screen mirroring при определённых обстоятельствах)

Без этого списка вы можете выбрать вендора, который не закроет требования, и потом всё переделывать.

**Выясните, что уже есть у головной компании.** Если у материнской компании уже заключен контракт с DRM-провайдером — это огромный плюс. Контракты с DRM-вендорами часто включают enterprise-условия, минимальные коммиты, и подписать новый контракт «с нуля» может занять 2–3 месяца юридического процесса. Уточните:

- с кем именно заключён контракт (BuyDRM, EZDRM, Castlabs DRMtoday, Axinom, NAGRA, Verimatrix)
- какие именно DRM-системы покрыты (FairPlay/Widevine/PlayReady — должны быть все три)
- есть ли SPEKE-совместимость (это стандартный протокол key provisioning, важно для гибкости)
- есть ли поддержка persistent licenses, если нужны оффлайн-просмотры
- какие у них SLA на license endpoint (для пика — должны держать тысячи license requests в секунду)

**Инвентаризация текущего состояния.** Список всего, что есть сейчас:

- сколько ассетов в каталоге, какой их объём
- сколько одновременных live-стримов (если есть)
- какие версии плееров на каких платформах работают
- какой процент трафика на каждую платформу (Safari/Chrome/Android/iOS/Smart TV)
- какие CDN используются и есть ли у них контракт с конкретным DRM-провайдером (некоторые CDN дают скидку при использовании «своего» партнёра)

## Этап 1. Выбор DRM-вендора (2–4 недели, может идти параллельно с этапом 0)

Поскольку головная компания скорее всего уже что-то выбрала, ваша задача здесь — **валидировать, что выбранный вендор подходит под ваши требования**, и закрыть юридические/коммерческие вопросы.

Главные вопросы при оценке вендора:

| Критерий | Почему важно |
|---|---|
| Покрытие FairPlay + Widevine + PlayReady | без всех трёх вы потеряете либо Apple, либо Android, либо Smart TV |
| SPEKE v2 поддержка | стандартный API для key provisioning, позволит сменить вендора без переписывания транскодера |
| License server latency p95 | прямо влияет на time-to-first-frame; должно быть <500ms |
| Multi-region deployment | для глобальной аудитории нужны региональные license-серверы |
| Persistent licenses | если планируете download-and-go (оффлайн) |
| Forensic watermarking | если major studios требуют |
| Concurrency control | для борьбы с password sharing |
| Цена за лицензию | $0.005–0.03 за выданную лицензию, скидки от объёма |
| SLA и поддержка | 24/7 vs business hours, особенно важно для live |

Минимальный набор сервисов, который вам реально нужен от вендора:

1. **Key provisioning API (SPEKE)** — packager идёт к нему за ключами на этапе шифрования.
2. **License server endpoints** для всех трёх DRM-систем — плеер ходит сюда за лицензией.
3. **Service certificates** для Widevine и FairPlay — раздаются один раз, держатся в конфиге плеера.
4. **Dashboard** для мониторинга — сколько лицензий выдано, какие ошибки, какие географии.
5. **Опционально:** persistent license support, watermarking, concurrency API.

В этом этапе также нужно подписать **DPP** (Deployment Production Pack) с Google для Widevine и заключить отдельный контракт с Apple на FairPlay (понадобятся ваши собственные FairPlay certificates от Apple — это бесплатно, но занимает 1–4 недели через Developer portal).

## Этап 2. Первая интеграция с license-сервером (1–2 недели)

Цель этого этапа — **не строить продакшен**, а на простейшем тестовом примере убедиться, что:

- вы можете запросить ключ через SPEKE и получить его
- этим ключом можно зашифровать тестовый файл (хоть ffmpeg + bento4 как разовый эксперимент)
- зашифрованный файл играется в shaka-player с лицензией от вендора
- вы понимаете формат challenge/response для каждой DRM-системы

Конкретные шаги:

1. Получить от вендора test credentials (обычно отдельный sandbox-эндпоинт).
2. Написать минимальный скрипт, который дёргает SPEKE и получает ключи + PSSH.
3. Запаковать любой тестовый MP4 в CMAF + cbcs с этими ключами через Shaka Packager.
4. Залить в S3, расшарить через CloudFront.
5. Запустить shaka-player demo с указанием license URL вендора, проверить во всех трёх браузерах: Safari (FairPlay), Chrome (Widevine), Edge (PlayReady).
6. Залогировать каждый шаг для отладки.

На этом этапе **очень полезно завести «эталонный ассет»** — простой короткий ролик, который вы по правильному pipeline собрали и шифровали. Он будет вашим reference на всех следующих этапах: «у нас новый плеер не играет — а эталонный играется? значит проблема в новом плеере, а не в DRM».

## Этап 3. Выбор и развёртывание нового транскодера/packager (2–4 недели)

Здесь ваш план говорит «переезжаем с Elemental на новый транскодер». Важная деталь, которую стоит проговорить: AWS Elemental — это не один продукт, а семейство. **MediaConvert** (VOD-транскодер) и **MediaLive** (live-транскодер) — отличные сервисы, и они нативно поддерживают DRM через SPEKE и **MediaPackage**. То есть, может быть, не стоит уходить от Elemental, а стоит **дополнить его MediaPackage**, который и закроет packaging + encryption.

Альтернативы по сценариям:

| Сценарий | Рекомендация |
|---|---|
| AWS-стек, VOD | MediaConvert (transcode) + MediaPackage VOD (package + encrypt через SPEKE) |
| AWS-стек, Live | MediaLive + MediaPackage (live) |
| Self-hosted, VOD | ffmpeg/SVT-AV1 (transcode) + Shaka Packager (package + encrypt) |
| Self-hosted, Live | OvenMediaEngine или nimble (transcode) + Shaka Packager origin |
| Хочется managed, не AWS | Bitmovin, Mux, api.video |

Я бы серьёзно рассмотрел Shaka Packager как нового packager даже если транскодинг останется в Elemental. Причина: он бесплатный, open-source, активно развивается Google, нативно поддерживает SPEKE, CMAF, cbcs, multi-DRM, low-latency. На него мигрировали Netflix, Disney+, многие другие. Архитектурно это будет ffmpeg/MediaConvert (транскодинг) → Shaka Packager (упаковка + шифрование) → S3.

На этом этапе важно сразу заложить:

- **CMAF контейнер** (fMP4 c init.mp4)
- **cbcs encryption mode** (для multi-DRM в одном пакете)
- **single set of segments** для FairPlay и Widevine/PlayReady
- **per-asset ключи** (не один ключ на всё), плюс отдельные ключи для разных уровней качества (если studio требует — например, 4K на отдельном ключе с обязательным L1)
- **разделение audio и video** в отдельные адаптационные потоки
- **CMAF chunks** если планируете low-latency

## Этап 4. Интеграция packager с license-сервером через SPEKE (1–2 недели)

Это конкретная работа — заставить новый транскодер на каждом задании ходить за ключами к вашему DRM-вендору и шифровать ими сегменты.

SPEKE flow:

1. На входе в pipeline появляется задание «обработать ассет X».
2. Транскодер транскодит в нужные битрейты.
3. Packager перед началом packaging делает POST на SPEKE endpoint вендора с `content_id`, списком key IDs, требуемыми DRM-системами.
4. SPEKE возвращает: для каждого key ID — content key (зашифрованный документом) и PSSH-данные для каждой DRM-системы.
5. Packager шифрует сегменты этими ключами, кладёт PSSH в init-сегменты, генерирует манифесты с правильными license URL.
6. Готовый ассет уходит в S3.

Параллельно делается **key management database** на вашей стороне: запись `{asset_id, content_id, key_ids[], created_at, encryption_scheme, ...}`. Это нужно для:

- ротации ключей (через какое-то время выпустить новые)
- отзыва ключей при компрометации
- мониторинга и аналитики
- авторизации (license server смотрит сюда «имеет ли этот пользователь право на этот content_id»)

**Важная деталь по авторизации:** license-сервер вендора обычно работает в одном из двух режимов:

- **Direct mode** — клиент идёт прямо в license-сервер вендора, с токеном, который вендор умеет проверять (обычно через ваш shared secret).
- **License proxy mode** — клиент идёт на ваш бэкенд, ваш бэкенд проверяет права пользователя по своей бизнес-логике (подписка активна? gео? concurrent streams?), потом форвардит запрос в вендора с серверным токеном.

Я **сильно рекомендую proxy mode** для production. Это даёт вам:
- полный контроль над авторизацией
- логи всех license requests на вашей стороне (для аналитики и анти-фрода)
- возможность отказывать в выдаче лицензии не зависимо от вендора
- защиту от выставления license endpoint вендора наружу

Direct mode хорош только для PoC.

## Этап 5. Доработка плеера (3–7 дней)

Ваше «вроде как доработок на стороне плеера очень мало» — почти правда, но не совсем. Реальный список:

**Базовая часть (1–2 дня):**
- добавить в конфиг hls.js `drmSystems` с тремя license URL (FairPlay/Widevine/PlayReady)
- реализовать `licenseXhrSetup` для прокидывания auth token пользователя
- настроить `serverCertificateUrl` для FairPlay (без сертификата FairPlay не работает)
- добавить обработку DRM-специфичных ошибок (`MANIFEST_PARSING_ERROR`, `KEY_LOAD_ERROR`, `KEY_SYSTEM_NO_ACCESS`)

**Менее очевидная часть (2–3 дня):**
- **fallback логика**: если устройство не поддерживает L1, а контент требует L1 — отдать сообщение «купите устройство с DRM поддержкой» или fallback на 720p
- **capability detection** на старте сессии: пройтись по requestMediaKeySystemAccess для всех robustness levels, понять что поддерживается, выбрать правильный вариант
- **token refresh**: если auth token у пользователя истёк во время воспроизведения, нужно его обновить и retry license request
- **persistent vs temporary sessions**: для оффлайна — persistent, иначе temporary
- **обработка license renewal**: license с TTL, надо переоформлять
- **error recovery**: на retry-able ошибках (network, 500 от license-сервера) — сделать backoff и retry; на permanent (403, expired token) — выкинуть пользователя

**Дополнительная часть:**
- **Smart TV / set-top boxes**: вы упомянули hls.js, но на Smart TV (Tizen, WebOS, Android TV) часто другие плееры — shaka-player или нативные. Если эти платформы в скоупе, нужна интеграция для каждой.
- **iOS native app**: AVPlayer работает с FairPlay нативно, но через свой API. Нужна работа iOS-разработчика.
- **Android native app**: ExoPlayer + Widevine, тоже отдельная работа.

## Этап 6. Тестирование (2–4 недели)

Это самый важный и самый часто недооцениваемый этап. DRM-баги очень тяжело диагностировать в продакшене — сообщения об ошибках уровня «MEDIA_KEYERR_OUTPUT» без контекста.

**Уровни тестирования:**

**1. Component testing (unit-level):**
- SPEKE call возвращает корректный response
- Шифрование packager даёт ожидаемые PSSH
- License-сервер выдаёт лицензию на валидный challenge
- License-сервер отказывает на невалидный challenge/токен

**2. Integration testing:**
- Эталонный ассет → каждый из трёх браузеров → должен играться
- Эталонный ассет → каждая из целевых платформ (Smart TV, iOS, Android)
- Невалидный токен → ожидаемая ошибка, ассет не играется
- Истёкший токен в середине воспроизведения → корректный handler

**3. Compatibility matrix testing:**
Это таблица «плеер × платформа × DRM × ассет». Минимум:
- Safari macOS + FairPlay + cbcs
- Safari iOS + FairPlay + cbcs
- Chrome desktop + Widevine + cbcs
- Edge + PlayReady + cbcs
- Chrome Android + Widevine + cbcs (отдельно L1 и L3 устройства)
- Firefox + Widevine
- Smart TV (Tizen, WebOS) — каждое поколение отдельно

Каждая платформа имеет свои quirks. На Smart TV это вообще отдельный мир — старые модели могут не поддерживать cbcs или новые версии Widevine.

**4. Load testing:**
- Сколько license requests/sec выдерживает ваш license proxy
- Что происходит при бурсте (например, premiere большого контента)
- Что происходит, если license-сервер вендора недоступен

**5. Negative testing:**
- Что видит пользователь, если у него device blocked
- Что если устаревший CDM (старая версия Widevine)
- Что если HDCP-протекция нарушена (внешний дисплей без HDCP 2.2)

**6. Studio compliance testing:**
Если будете показывать контент major studios, они часто требуют прохождения их собственных DRM compliance тестов. Это может занять отдельный месяц с их аудиторами.

**Метрики, которые надо мерить с самого начала:**
- Time to first frame (TTFF) до и после DRM
- License request success rate
- License request p50/p95/p99 latency
- Playback failure rate by error type
- DRM robustness distribution (сколько пользователей на L1 vs L3)

## Этап 7. Постепенный rollout в продакшен (2–4 недели)

Тут важно сделать **canary deployment**, а не «всё включили в один день».

**Структура каталога:**

В метаданных каждого ассета должен появиться флаг `drm_required: bool` или `drm_profile: enum('none', 'widevine_l3', 'widevine_l1', ...)`. Это позволяет:

- старые ассеты остаются с `drm_required: false`, играются через старый pipeline
- новые ассеты помечаются нужным DRM-профилем, играются через новый
- можно постепенно «перешифровывать» старые ассеты, помечая флаг

**Стадии rollout:**

1. **Stage 1 — внутреннее тестирование (1 неделя):** новый pipeline работает, но включён только для внутренних аккаунтов. Команда смотрит контент сама, ловит баги.

2. **Stage 2 — feature flag для 1% пользователей (1 неделя):** один новый ассет, доступен 1% пользователей. Мерим метрики, сравниваем с базовым уровнем.

3. **Stage 3 — расширение до 10%, потом 50%, потом 100% (2 недели):** постепенно увеличиваем долю. На каждом шаге смотрим на metric regression.

4. **Stage 4 — добавление нового контента всегда через DRM:** все новые ассеты после даты X идут только через новый pipeline.

5. **Stage 5 — постепенное «перешифровывание» старого каталога:** топ-100 ассетов перешифровать в DRM-формат в первую очередь, потом по убыванию популярности.

**Плеер должен уметь оба пути:**

Это критично — плеер на старте загрузки ассета смотрит на флаг и решает, что делать:

```js
async function playAsset(assetId) {
  const meta = await fetchAssetMetadata(assetId);
  
  if (meta.drm_required) {
    const hls = new Hls({
      drmSystems: {
        'com.apple.fps': { licenseUrl: ..., serverCertificateUrl: ... },
        'com.widevine.alpha': { licenseUrl: ... },
        'com.microsoft.playready': { licenseUrl: ... }
      },
      licenseXhrSetup: (xhr) => xhr.setRequestHeader('Authorization', `Bearer ${token}`)
    });
    hls.loadSource(meta.cmaf_manifest_url);
  } else {
    const hls = new Hls();
    hls.loadSource(meta.legacy_manifest_url);
  }
}
```

**Старые плееры и новый контент:** вы правильно отметили — старые версии плеера не смогут играть новый DRM-контент. Тут возможны два подхода:

1. **Force update:** для новых ассетов проверять минимальную версию плеера, отказывать старым с сообщением «обновите приложение».
2. **Graceful degradation:** показывать старым клиентам только legacy-контент. Хуже UX, но без принудительного обновления.

Для web и mobile приложений обычно используют (1). Для Smart TV — иногда вынуждены делать (2), потому что update Smart TV приложений у пользователей идёт медленно.

## Этап 8. Что остаётся после релиза (continuous)

Не забыть на длинной дистанции:

- **Ротация ключей** — каждые N месяцев перешифровывать особо ценный контент с новыми ключами
- **Аналитика license requests** — мониторинг аномалий (один пользователь дёргает тысячу лицензий — бот)
- **CDM updates** — Widevine CDM обновляется браузерами, иногда меняются требования; нужен continuous compatibility testing
- **Vendor SLA monitoring** — алерты, если license-сервер вендора деградирует
- **Studio reporting** — некоторые контракты требуют ежемесячных отчётов о количестве license requests, нарушениях DRM, попытках reverse engineering

## Сводный таймлайн и оценка

Если делать последовательно одной небольшой командой (2–3 backend + 1 player + 1 DevOps):

| Этап | Сроки | Зависимости |
|---|---|---|
| 0. Подготовка, инвентаризация, требования | 1–2 недели | — |
| 1. Выбор/валидация DRM-вендора | 2–4 недели | этап 0 |
| 2. PoC интеграции с license-сервером | 1–2 недели | этап 1 (test creds) |
| 3. Развёртывание нового packager | 2–4 недели | параллельно с 1–2 |
| 4. SPEKE-интеграция packager + license | 1–2 недели | этапы 2, 3 |
| 5. Доработка плеера | 1 неделя | параллельно с 4 |
| 6. Тестирование | 2–4 недели | этапы 4, 5 |
| 7. Rollout | 2–4 недели | этап 6 |
| **Итого** | **3–5 месяцев** | |

Параллелизм может срезать до 2–3 месяцев, но юридические вопросы (контракт с вендором, FairPlay сертификат от Apple) часто становятся блокером, который сложно ускорить.

## Главные риски на проекте

Чтобы вы заранее знали, на что смотреть особенно внимательно:

- **Юридические задержки с вендором/Apple** — заложите buffer 4+ недель
- **Несовместимость со старыми Smart TV** — может потребовать держать legacy pipeline дольше планируемого
- **Studio compliance audit** — если ваш контракт это требует, может прийти после rollout и заставить переделывать
- **Performance regression на TTFF** — DRM добавляет 200–500ms к старту, может потребоваться оптимизация (parallel license + first segment fetch)
- **CORS и certificate pinning** в мобильных приложениях — часто всплывают в последний момент
- **Persistent licenses + revocation** — если нужны offline downloads, это отдельный сложный механизм, не пытайтесь сделать его в первой версии

Если уточните несколько деталей — могу помочь с более прицельным планом по проблемным частям:

1. Какой основной use-case: VOD-каталог, live-стриминг, или оба?
2. Какие платформы зрителей в скоупе (web, iOS, Android, Smart TV — какие именно)?
3. Сейчас на AWS Elemental — какие конкретно сервисы (MediaConvert, MediaLive, MediaStore, MediaPackage)?
4. Какой объём каталога — десятки, тысячи, десятки тысяч ассетов?
5. Известно ли уже, с каким DRM-вендором есть контракт у головной компании?
