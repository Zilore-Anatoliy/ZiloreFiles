# Zilore Files — v0.0.6 build (73914)

[![Release](https://img.shields.io/github/v/release/Zilore-Anatoliy/ZiloreFiles?label=Release&color=2ea44f)](https://github.com/Zilore-Anatoliy/ZiloreFiles/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9337)-3DDC84?logo=android&logoColor=white)](https://github.com/Zilore-Anatoliy/ZiloreFiles/releases)
[![Form Factors](https://img.shields.io/badge/UI-Phone%20%7C%20Tablet%20%7C%20Android%20TV%20%7C%20Android%20Auto-1f6feb)](#адаптивность-под-4-форм-фактора)
[![Website](https://img.shields.io/badge/Site-fm.zilore.app-0969da)](https://fm.zilore.app)

Универсальный файловый менеджер и медиакомплекс для **смартфонов, планшетов, Android TV, Google TV и Android Auto**: Проводник, Архиватор, Текстовый и код-редактор, Просмотр PDF/FB2/EPUB/офисных документов и фото, **Zilore Аудиоплеер** с 64-bit C++20/NEON DSP и онлайн-радио, **Zilore Видеоплеер** (4K HDR10+ / AFR / HDMI Passthrough / TorrServe / Seedpipe), сетевой и облачный клиент, драйвер USB OTG, Local ADB и локальные серверы сети.

---

## Скачать и ссылки

* **Последний релиз (APK):** [GitHub Releases (`v0.0.6`)](https://github.com/Zilore-Anatoliy/ZiloreFiles/releases/latest)
* **Официальный сайт:** [fm.zilore.app](https://fm.zilore.app)
* **Канал релизов Telegram:** [t.me/zilorefiles](https://t.me/zilorefiles)
* **Чат сообщества:** [t.me/zilorechat](https://t.me/zilorechat)
* **Обсуждение на 4PDA:** [Тема Zilore Files на 4PDA](https://4pda.to/forum/index.php?showtopic=1131645)
* **Поддержка:** `support@zilore.app`

---

## Основные возможности

### Файлы, архивы и хранилище
* **Проводник:** вкладки, двухпанельный режим на планшетах и ТВ, быстрый поиск, сортировки, анализатор занятого места, инспектор памяти UFS/eMMC и встроенный установщик `.apk` / `.apks` / `.xapk`.
* **Архиватор:** ZIP (включая AES), 7z, RAR, TAR, GZ, BZ2, XZ, ZSTD, ISO, многотомные архивы и предпросмотр содержимого без полной распаковки.
* **USB OTG:** встроенный драйвер `FAT32 / exFAT / NTFS / EXT4` + диагностика S.M.A.R.T.
* **Просмотрщики и редактор:** PDF (тайловый рендер высокого DPI, 4 темы), читалка книг (`FB2 / EPUB / TXT`), просмотр фото, офисные документы и текстовый/код-редактор с подсветкой синтаксиса.

### Zilore Аудиоплеер и C++20 / ARM NEON DSP
* **Нативный 64-bit Double DSP (`C++20 / ARM NEON`):** 5 / 10 / 15 / 32-полосный графический и параметрический эквалайзер (AutoEQ), тонокоррекция, ReplayGain, BS2B Crossfeed, True-Peak Look-Ahead лимитер и TPDF-дизеринг.
* **Прямые аудиотракты:** Real-Time `AAudio Exclusive / Low-Latency` (`SCHED_FIFO` `dataCallback` + lock-free SPSC-буфер), прямой USB-DAC `usbfs` (UAC 1.0/2.0, Native DSD / DoP, база quirks), Android 14+ Bit-Perfect Mixer API и умный 128-tap Kaiser Sinc ресемплер (`0% CPU` при совпадении частот).
* **Функции медиатеки:** Gapless, кроссфейды, CUE-листы, редактор тегов с онлайн-поиском, тексты песен, режим аудиокниг (главы и закладки), онлайн-радио и «Монитор тракта».

### Zilore Видеоплеер (4K HDR10+ и домашний кинотеатр)
* **Многоканальный звук (`2.0 / 2.1 / 5.1 / 7.1`):** нативный C++20/NEON движок с фазово-когерентным кроссовером **Linkwitz-Riley 4-го порядка (24 дБ/окт, `60 / 80 / 100 / 120 / 150 Гц`)**, упаковкой `2.1-in-5.1` для HDMI-AVR (LFE в слоте 3), авто-даунмиксом `ITU-R BS.775-3` и защитой динамиков `Subsonic HPF 28 Гц`.
* **Кино-DSP без двойного сжатия:** 64-bit режим **«Речь»** (`110 Гц` HPF, `1.8 кГц +3.5 дБ`, центр `FC +3.5 дБ`), **«Ночной кинорежим 2.0»** (Noise Gate `-55 dBFS`, Soft-Knee `6 дБ`, Look-Ahead `3 мс`, ослабление LFE `-6 дБ`) и буст громкости `100–200%` с мгновенным переключением на лету.
* **HDMI Passthrough, S/PDIF, CEC и Lip-Sync:** `HDMI eARC / ARC` (`AC-3`, `E-AC-3 / Atmos`, `DTS`, `DTS-HD`, `TrueHD`) с опцией обхода EDID, защита оптики `S/PDIF ≤ 48 кГц`, полноценный `HDMI-CEC` + автопауза при Standby и **A/V Lip-Sync `±1 500 мс`** с памятью по каждому устройству.
* **AFR и HDR:** гибридный Auto Frame Rate (замер истинного PTS-FPS `23.976 / 29.97`, мультидисплейность USB-C HDMI / DeX, LTPO 60–144 Гц, QMS/VRR, мост `afrd` UDP), автооткат Dolby Vision Profile 7/8 → HDR10, Picture-in-Picture, онлайн-потоки **TorrServe / Seedpipe / Jellyfin**, субтитры `.srt / .vtt / .ass` и SQLite-история просмотров с наследованием озвучки сериала.

### Сеть, облака, серверы и инструменты
* **Сетевые и облачные клиенты:** `SMBv3`, `SFTP`, `FTPS`, `WebDAV`, Google Drive, Dropbox, Яндекс.Диск, Mail.Ru Cloud, NextCloud.
* **Встроенные серверы локальной сети:** Zilore Web (HTTPS / TLS 1.3 с нулевым инлайн-JS и строгим CSP), WebDAV, FTP и DLNA Cast.
* **Терминал и Local ADB:** локальный shell, беспроводное сопряжение и отладка Local ADB без сторонних утилит.

---

## Адаптивность под 4 форм-фактора

| Платформа | Особенности интерфейса и тракта |
| :--- | :--- |
| **Смартфоны** | Портретный и компактный ландшафтный UI, жестовое управление видеоплеером, PiP, авто-даунмикс `5.1/7.1 → 2.0` + Subsonic HPF `28 Гц` |
| **Планшеты и складные** | Двухпанельный проводник и медиатека, адаптивные модальные карточки, поддержка 120–144 Гц LTPO и USB-C HDMI / DeX |
| **Android TV / Google TV** | Нативный D-Pad фокус без ловушек, ТВ-баннер, HDMI-AFR + QMS/VRR + `afrd`, HDMI-CEC и eARC/ARC/S/PDIF Bitstream |
| **Android Auto** | Водительский пульт с крупными элементами (`>= 60–72 dp`), Driver Safety UX, салонный профиль `-1.5 dBTP / 48 кГц` и строгий обход AFR |

---
