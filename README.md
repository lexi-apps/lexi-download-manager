<div align="center">

<img src="assets/lexi-icon.png" width="96" height="96" alt="Lexi Download Manager">

# Lexi Download Manager

Free, local-first multi-part download manager for Windows with video sites, VOD HLS/DASH capture, Debrid, torrents, and bundled browser extensions.

[![Latest release](https://img.shields.io/github/v/release/lexi-apps/lexi-download-manager?style=flat-square&label=release&color=2ea043)](https://github.com/lexi-apps/lexi-download-manager/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/lexi-apps/lexi-download-manager/total?style=flat-square&color=0969da)](https://github.com/lexi-apps/lexi-download-manager/releases)
[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Install-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln)
[![Firefox Add-ons](https://img.shields.io/badge/Firefox%20Add--ons-Install-FF7139?style=flat-square&logo=firefox&logoColor=white)](https://addons.mozilla.org/firefox/addon/lexi-download-manager/)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078d4?style=flat-square)
![Price](https://img.shields.io/badge/price-freeware-6e40c9?style=flat-square)
[![Website](https://img.shields.io/badge/website-lexiapps.dev-ff5a36?style=flat-square)](https://lexiapps.dev/lexi-download-manager/)
[![Discord](https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/HN9eWThUn2)
[![Patreon](https://img.shields.io/badge/patreon-support-f96854?style=flat-square&logo=patreon&logoColor=white)](https://www.patreon.com/cw/LexiApps)
[![Buy Me a Coffee](https://img.shields.io/badge/buy%20me%20a%20coffee-tip-ffdd00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/lexiapps)

### [Download Lexi Download Manager 0.5.3 for Windows](https://github.com/lexi-apps/lexi-download-manager/releases/latest)

<sub>Run <code>Lexi-Setup-0.5.3.exe</code> · Windows 10 or Windows 11 (64-bit) · Extensions: <a href="https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln">Chrome Web Store</a> · <a href="https://addons.mozilla.org/firefox/addon/lexi-download-manager/">Firefox Add-ons</a></sub>

[Overview](#overview) · [See It in Action](#see-it-in-action) · [Features](#features) · [Screenshots](#screenshots) · [Installation](#installation) · [FAQ](#faq) · [Türkçe](#türkçe)

<br>

<img src="assets/cards/lexi-dm-demo.gif" width="880" alt="Lexi Download Manager v0.3.2 — Zero Save-As 3-Stage Floating Dialog, Bundled Extensions & 4K Video Demo">

<sub>~10-second interactive highlight — 3-stage floating dialog, bundled extensions &amp; batch link grabber · <a href="https://lexiapps.dev/lexi-download-manager/#dm-video">Watch full 40s 1080p 60fps showcase on website ↗</a></sub>

</div>

---

## See It in Action

<table>
  <tr>
    <td width="50%">
      <a href="assets/cards/card-hero.png"><img src="assets/cards/card-hero.png" alt="Lexi Download Manager v0.3.2 — Free Multi-Part Download Manager for Windows"></a>
    </td>
    <td width="50%">
      <a href="assets/cards/card-dialog.png"><img src="assets/cards/card-dialog.png" alt="Zero Browser Save-As and Live 3-Stage IDM-Style Floating Download Dialog"></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="assets/cards/card-extensions.png"><img src="assets/cards/card-extensions.png" alt="Bundled Chrome, Edge, Brave, Opera, Vivaldi, Firefox & Tor Extensions with Batch Link Grabber"></a>
    </td>
    <td width="50%">
      <a href="assets/cards/card-video.png"><img src="assets/cards/card-video.png" alt="1,000+ Video Sites, 4K/MP3 Quality Picker, Clip Trimming & SponsorBlock"></a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="assets/cards/card-hosts.png"><img src="assets/cards/card-hosts.png" alt="Debrid Services (Real-Debrid, AllDebrid, TorBox, Debrid-Link), Modern File Hosts & BitTorrent Queues"></a>
    </td>
    <td width="50%">
      <a href="assets/cards/card-security.png"><img src="assets/cards/card-security.png" alt="New in v0.3.2 — End-to-End SOCKS5/SOCKS5h & Tor Proxy, DPAPI Vault, SHA-256 & Defender Shield"></a>
    </td>
  </tr>
</table>

---

## Overview

Lexi Download Manager brings multi-part HTTP/HTTPS downloads, organized queues, video extraction, VOD HLS stream capture, BitTorrent, Debrid services, and cloud file hosts together in a clean Windows desktop application.

Your download history, encrypted cookies, credentials, Debrid API keys, and extension pairing tokens remain strictly on your own machine. Communication between your browser and Lexi runs locally over `127.0.0.1:19847` with zero accounts, zero advertisements, and zero telemetry.

## Features

| Capability | Details |
|---|---|
| **Multi-part acceleration & queues** | Splits files into parallel connections via `aria2c` and a multi-connection work-stealing native HTTP engine with pause/resume, automatic retries, live speed SVG charts, piece bitfield bars, drag-and-drop queue ordering, and multiple custom queues with independent concurrency limits and per-queue start/pause controls. |
| **Video sites & clip trimming** | Downloads from YouTube and 1,000+ video sites (`yt-dlp` + `FFmpeg`) with quality profiles, optional clip trimming (`ss`, `mm:ss`, or `hh:mm:ss` start/end timestamps), SSRF-guarded thumbnail previews, SponsorBlock chapter skipping, metadata embedding, playlist selection, audio-only (`m4a` / `opus`), and subtitles. |
| **VOD HLS/DASH capture, series batch & subtitles** | The browser extension captures VOD HLS and VOD MPEG-DASH streams with automatic 3-tier HTTP 403 adaptation and `Origin` handling, detects multi-episode series pages (including SPA `<button>` switchers) with 2-tab parallel scanning, captures `.vtt`/`.srt`/`blob:`/HLS-embedded subtitles (save `.srt` sidecar or single-pass lossless FFmpeg soft-sub embed), persists pending subtitle metadata across restarts, and merges completed episodes via a dedicated Series Merge modal with live FFmpeg progress and time-shifted subtitles. |
| **BitTorrent & magnet links** | Supports magnet URIs and local `.torrent` files, optional Windows default magnet handler registration, selective multi-file `.torrent` file picker, live global upload speed limit (`KB/s`), and configurable post-download seed time/ratio limits. |
| **Debrid & 59 file host families (200+ mirrors)** | Built-in **Real-Debrid**, **AllDebrid**, **TorBox**, and **Debrid-Link** support using write-only encrypted API keys with smart 3-mode routing (`directFirst` / `debridFirst` / `debridOrExtensionOnly`), per-host connection & concurrency ceilings, and automatic short-lived token refresh. Native resolvers for **Pixeldrain** (7 mirrors + `/l/` lists + `/d/`), **Buzzheavier** (`bzzhr.co/.to`, `trashbytes.net`, `flashbang.sh`, `fuckingfast`), **1Fichier** (13 mirrors + passwords), **MediaFire** (`/folder/`), **Krakenfiles**, **MEGA** (files & folders), **Gofile** (passwords & folders), **Google Drive** (files & `/drive/folders/`), **Yandex Disk**, **Dropbox**, **Koofr**, **SwissTransfer**, **Workupload**, **Mail.ru Cloud**, **Cyberfile**, **Bunkr**, **Ranoz.gg**, **Rootz.so**, **Mixdrop**, **Catbox/Litterbox**, **FileDitch**, **Upload.ee**, **GameBanana**, **ShareMods**, **ModsFire**, **UploadHaven**, and **OneDrive**, plus 32 CAPTCHA-gated Debrid/extension hosts with 1-click **"Open in browser"** handoff and opt-in **Click'n'Load 2 (Filecrypt)** support (`127.0.0.1:9666`, off by default). |
| **Official & bundled browser extensions** | 1-click install from [Chrome Web Store](https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln) (Chrome, Edge, Brave, Opera, Vivaldi) and [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/lexi-download-manager/), plus bundled Chromium (`v0.5.3`) and Firefox (`v0.5.3`) files inside the installer for offline setup. Automatically wakes a closed Lexi app in the tray via a Native Messaging Host (`com.lexi.downloadmanager`), eliminates native browser Save-As popups when Lexi is active, includes a 15-minute browser handback bridge, Universal Series/Episode Batch Downloader (with SPA button support), Batch Link Grabber (`Alt+Shift+G`, live search/regex/ext filters & `{host}-{date}` templates, up to 2,000 links), floating panel 1-click `Series (N)` & subtitle mode switch, per-site toggle, `Alt`-click bypass, and expired link refresh. |
| **3-stage download dialog & drop-zone** | Floating **IDM-style 3-stage download dialog** (Save Prompt with live free disk space & recent folder chips -> Live Progress with SVG speed chart, segment bars & inline speed limit -> Completion summary), paired with an always-on-top **Floating Drop-Zone** widget for dragging URLs and `.torrent` files directly. |
| **Automation & organization** | Custom download rules with a live dry-run **Rule Tester** (by extension, domain, or URL pattern -> folder, speed limit, naming template, post-action), custom categories, RSS/Atom feed subscriptions, watched folders (`.torrent` / `.txt`), duplicate download warnings, and Windows taskbar progress indicator. |
| **Power-user interface** | Row hover quick-actions, inline **Refresh link** on expired `403`/`410` downloads, 1-click StatusBar **Speed Throttler ("Snail Mode")**, 1-click **SHA-256/MD5 Verify** and **Archive Extract (`7z`)** in the Details panel, customizable table density & visible columns, combined **Status + Category + Queue** filter chips, live English/Turkish **Settings** search, and `{host}`/`{date}` Batch Add preview. |
| **Privacy, encryption & Tor/proxy** | Stores saved cookies, HTTP authentication, proxy credentials, site logins, Debrid keys, and extension pairing token (`X-Lexi-Token`) encrypted on your PC. Supports end-to-end global or per-download HTTP, HTTPS, and SOCKS5/SOCKS5h proxies (direct, Debrid, file hosts, MEGA, HLS, and `yt-dlp`) as well as built-in Tor routing. |
| **Integrity & automatic backups** | Expected checksum verification (SHA-256 / MD5), mirror URL fallback, automatic Windows Defender scan, daily automatic database backups (`7` automatic, `20` manual), and safe settings export/import. |
| **Self-updating & languages** | Background auto-updates for Lexi and its bundled tools via GitHub Releases, full real-time **English** and **Turkish** UI switching, and built-in redacted diagnostic issue reporting. |

## Screenshots

| Main window | Floating dialog — Stage 1 (Confirm) | Floating dialog — Stage 2 (Live Progress) |
|---|---|---|
| <img src="assets/screenshots/main.png" alt="Main window"> | <img src="assets/screenshots/dialog-stage1.png" alt="Floating dialog Stage 1 Confirm"> | <img src="assets/screenshots/dialog-stage2.png" alt="Floating dialog Stage 2 Live Progress"> |

| Floating dialog — Stage 3 (Completed) | Bundled Extension Popup | Batch Link Grabber (`Alt+Shift+G`) |
|---|---|---|
| <img src="assets/screenshots/dialog-stage3.png" alt="Floating dialog Stage 3 Completed"> | <img src="assets/screenshots/extension-popup.png" alt="Extension popup"> | <img src="assets/screenshots/link-grabber.png" alt="Batch Link Grabber"> |

| Video Quality & Clip Trimming | Tabbed Settings & Live Search |
|---|---|
| <img src="assets/screenshots/video-format.png" alt="Choose video format and clip trim"> | <img src="assets/screenshots/settings.png" alt="Tabbed Settings"> |

## Installation

- **Desktop Installer:** Download **`Lexi-Setup-0.5.3.exe`** from the [latest release](https://github.com/lexi-apps/lexi-download-manager/releases/latest) and run it. Because the binary is not code-signed yet, Windows SmartScreen may show a prompt — click **More info -> Run anyway**.
- **Browser Extension:** Install in one click from the [Chrome Web Store](https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln) (Chrome, Edge, Brave, Opera, Vivaldi) or [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/lexi-download-manager/). Bundled local `0.5.3` extension files also remain inside **Settings -> Browser extension -> Manual / local files** for offline setups.
- **Requirements:** Windows 10 or Windows 11 (64-bit).

## FAQ

<details>
<summary><b>Is it really free?</b></summary>

Yes. Every feature in Lexi Download Manager is free, with no advertisements, no user accounts, and no paid tier.
</details>

<details>
<summary><b>How do updates work?</b></summary>

Lexi checks GitHub Releases for newer versions automatically, verifies package integrity, downloads updates in the background, and installs them cleanly when you exit (or when you restart to apply).
</details>

<details>
<summary><b>Clicking a magnet link opens another program.</b></summary>

Lexi never replaces your existing torrent client automatically. Go to **Settings -> Torrent -> Make default torrent app** and assign Lexi for `magnet` and `.torrent` in Windows Default apps.
</details>

<details>
<summary><b>How does the browser extension handle my privacy?</b></summary>

All captured URLs, session cookies, and page media links stay on your PC and are transmitted solely to Lexi at `127.0.0.1:19847`. Nothing is ever uploaded to external servers. Read the full [Privacy Policy](PRIVACY.md).
</details>

<details>
<summary><b>What are the other files in each release?</b></summary>

- `latest.yml` and `.blockmap`: metadata used by the automatic updater.
- `*.tar.xz`, `*.7z`, `lexi-ffmpeg-*-build-recipe.zip`, `SHA256SUMS.txt`: complete source code archives and checksums for the bundled open-source tools (`aria2`, `GMP`, `FFmpeg`, `7-Zip`), published to comply with their respective licenses.
</details>

## Support

If Lexi saves you time, you can support ongoing development and code-signing certificate costs via Patreon or Buy Me a Coffee:

[![Support Lexi on Patreon](https://img.shields.io/badge/Support%20Lexi%20on-Patreon-f96854?style=flat-square&logo=patreon&logoColor=white)](https://www.patreon.com/cw/LexiApps)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a-Coffee-ffdd00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/lexiapps)

## More from Lexi Apps

- **Official Website:** [lexiapps.dev/lexi-download-manager](https://lexiapps.dev/lexi-download-manager/)
- **Discord Community:** [discord.gg/HN9eWThUn2](https://discord.gg/HN9eWThUn2)
- **[Lexi Ren'Py Translator](https://github.com/lexi-apps/lexi-renpy-translator):** Translation tool for Ren'Py visual novels with automatic backups and glossary support.
- **[LexiDictate](https://github.com/lexi-apps/lexi-dictate):** Sub-second system-wide voice dictation for Windows powered by Gemini Live and Flash.

## License

Lexi Download Manager is free to use (freeware). Lexi's own application source code is proprietary and is not published in this release repository. Bundled open-source components retain their respective licenses; see **Settings -> About -> License and third-party notices** in the app or review the published source archives on the Releases page.

## Contact

Bug reports and questions: **lexiapps@protonmail.com** — or use **Settings -> About -> Report a problem** inside the app.

---

## Türkçe

Windows 10 ve 11 (64-bit) için ücretsiz, reklam içermeyen ve tam yerel çalışan indirme yöneticisi: paralel çok parçalı hızlandırma, çoklu indirme sıraları, klip kesmeli video indirme, VOD HLS/DASH akış yakalama, Debrid servisleri, torrent ve gömülü tarayıcı eklentileri.

**[En Son Sürümü İndir (v0.5.3)](https://github.com/lexi-apps/lexi-download-manager/releases/latest)** · **[Chrome Web Store](https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln)** · **[Firefox Eklentileri](https://addons.mozilla.org/firefox/addon/lexi-download-manager/)** · **[Resmi Web Sitesi](https://lexiapps.dev/lexi-download-manager/)** · **[Discord Topluluğu](https://discord.gg/HN9eWThUn2)**

### Öne Çıkan Özellikler

| Özellik | Ayrıntılar |
|---|---|
| **Çok parçalı indirme ve sıralar** | Dosyaları `aria2c` ve çok bağlantılı iş paylaşan yerel HTTP motoruyla paralel parçalara bölerek hızlandırır. Duraklat/devam ettir, otomatik yeniden deneme, canlı hız grafiği, parça çubukları, sürükle-bırak öncelik ve bağımsız eşzamanlılık/duraklatma sunan çoklu indirme sıraları içerir. |
| **Video siteleri ve klip kesme** | YouTube ve 1.000+ siteden kalite profilleri, başlangıç/bitiş zamanıyla klip kesme (`sn`, `dd:sn`, `ss:dd:sn`), güvenli küçük resim önizlemesi, SponsorBlock, bölüm/meta veri gömme, oynatma listesi seçimi, yalnız ses ve altyazı desteğiyle indirir. |
| **VOD HLS/DASH yakalama, seri toplu indirme & altyazı** | Tarayıcı eklentisi 3 kademeli 403/Origin korumasıyla VOD HLS ve VOD MPEG-DASH yayınlarını yakalar; SPA `<button>` bölüm seçicilerini de tanıyan 2 sekmeli paralel seri tarayıcıyla bölümleri toplar; `.vtt`/`.srt`/`blob:` ve HLS içi altyazıları yakalayıp yanına `.srt` kaydeder veya tek geçişli kayıpsız FFmpeg ile MP4'e gömer; yeniden başlatmalarda altyazı kaydını korur ve canlı ilerleme gösteren Seri Birleştirme penceresiyle bölümleri birleştirir. |
| **Torrent ve magnet bağlantıları** | Magnet bağlantıları ve `.torrent` dosyalarını destekler. Çok dosyalı torrentlerde seçici dosya indirme penceresi, canlı genel yükleme hızı sınırı (`KB/sn`) ve ayarlanabilir paylaşım sınırı sunar. |
| **Debrid ve 59 dosya sitesi ailesi (200+ ayna)** | Şifreli ve gizli tutulan API anahtarlarıyla 3 modlu akıllı yönlendirme sunan **Real-Debrid**, **AllDebrid**, **TorBox** ve **Debrid-Link** desteği; host bazlı bağlantı/eşzamanlılık koruması ve otomatik jeton yenileme. **Pixeldrain** (7 ayna + `/l/` + `/d/`), **Buzzheavier** (`bzzhr.co/.to`, `trashbytes.net`, `flashbang.sh`, `fuckingfast`), **1Fichier** (13 ayna + parola), **MediaFire** (`/folder/`), **Krakenfiles**, **MEGA** (dosya & klasör), **Gofile** (parola & klasör), **Google Drive** (`/drive/folders/`), **Yandex Disk**, **Dropbox**, **Koofr**, **SwissTransfer**, **Workupload**, **Mail.ru Cloud**, **Cyberfile**, **Bunkr**, **Ranoz.gg**, **Rootz.so**, **Mixdrop**, **Catbox/Litterbox**, **FileDitch**, **Upload.ee**, **GameBanana**, **ShareMods**, **ModsFire**, **UploadHaven** ve **OneDrive** yerleşik çözücüleri; ayrıca 32 CAPTCHA korumalı site için tek tık **"Tarayıcıda aç"** ve isteğe bağlı **Click'n'Load 2 (Filecrypt)** desteği. |
| **Resmi ve gömülü tarayıcı eklentileri** | [Chrome Web Store](https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln) (Chrome, Edge, Brave, Opera, Vivaldi) ve [Firefox Eklentileri](https://addons.mozilla.org/firefox/addon/lexi-download-manager/) üzerinden tek tıkla kurulum; ayrıca çevrimdışı/elle kurulum için Chromium ve Firefox `0.5.3` paketleri kurulum paketinin içinde hazır gelir. Lexi kapalıysa Native Messaging Host (`com.lexi.downloadmanager`) üzerinden tepside otomatik uyandırır; Lexi etkinken yerel tarayıcı Save-As penceresi açılmaz; 15 dakikalık geri devir köprüsü, SPA buton destekli Evrensel Seri Tarayıcısı, canlı arama/regex/şablonlu Toplu Bağlantı Toplayıcı (`Alt+Shift+G`), yüzen panelde `Seri (N)` düğmesi, eşleştirme kodu ve bağlantı yenileme içerir. |
| **3 aşamalı pencere ve kayan sepet** | Kayan **IDM tarzı 3 aşamalı indirme penceresi** (canlı boş disk alanı ve hızlı klasörler -> SVG hız grafiği, segment çubukları ve satır içi hız limitiyle canlı ilerleme -> Tamamlandı özeti) ile doğrudan URL ve `.torrent` sürüklenebilen her zaman üstte **Kayan Bırakma Sepeti** sunar. |
| **Gelişmiş arayüz ve otomasyon** | Satır üzeri hızlı işlemler, süresi dolan `403`/`410` görevlerde satır içi **Bağlantıyı yenile**, alt çubuktan tek tık **Hız Sınırlayıcı ("Salyangoz Modu")**, Ayrıntılar panelinde tek tık **SHA-256/MD5 doğrulama** ve **`7z` arşiv açma**, canlı **Kural Test Aracı**, özelleştirilebilir tablo yoğunluğu/sütunlar, birleşik **Durum + Kategori + Sıra** filtreleme, Türkçe/İngilizce **Ayarlar araması**, RSS/Atom akışları ve izlenen klasörler. |
| **Gizlilik, Tor/vekil ve yedekleme** | Hesap, reklam veya telemetri içermez; kayıtlı çerezler, vekil şifreleri, site hesapları ve Debrid anahtarları bilgisayarınızda şifreli tutulur. Genel/görev bazlı uçtan uca HTTP, HTTPS ve SOCKS5/SOCKS5h vekil desteği, yerleşik Tor yönlendirmesi, SHA-256/MD5 doğrulaması, Windows Defender taraması ve günlük otomatik yedekler sunar. |

### Kurulum

- **Kurulum Paketi:** [En son sürümden](https://github.com/lexi-apps/lexi-download-manager/releases/latest) **`Lexi-Setup-0.5.3.exe`** dosyasını indirip çalıştırın. Dijital imza sertifikası henüz bulunmadığı için Windows SmartScreen uyarısı çıkarsa **Ek bilgi -> Yine de çalıştır** seçin.
- **Tarayıcı Eklentisi:** [Chrome Web Store](https://chromewebstore.google.com/detail/lexi-download-manager/kddhaiacbpnikofoopikaapaehfaklln) (Chrome, Edge, Brave, Opera, Vivaldi) veya [Firefox Eklentileri](https://addons.mozilla.org/firefox/addon/lexi-download-manager/) üzerinden tek tıkla kurabilirsiniz. Çevrimdışı veya elle kurulum için gömülü `0.5.3` dosyaları da **Ayarlar -> Tarayıcı eklentisi -> Elle kur / yerel dosyalar** altında hazırdır.
- **Gereksinim:** Windows 10 veya Windows 11 (64-bit).

### Sık Sorulan Sorular

<details>
<summary><b>Gerçekten ücretsiz mi?</b></summary>

Evet. Lexi Download Manager'daki tüm özellikler ücretsizdir; reklam, kullanıcı hesabı zorunluluğu veya ücretli sürüm bulunmaz.
</details>

<details>
<summary><b>Güncellemeler nasıl çalışır?</b></summary>

Uygulama çalışırken yeni sürümleri arka planda otomatik kontrol eder, doğrulayarak indirir ve uygulamayı kapattığınızda (veya yeniden başlattığınızda) sorunsuzca kurar.
</details>

<details>
<summary><b>Magnet bağlantısına tıklayınca başka program açılıyor.</b></summary>

Lexi mevcut torrent programınızın yerini kendiliğinden almaz. **Ayarlar -> Torrent -> Varsayılan torrent programı yap** düğmesini kullanıp Windows Varsayılan uygulamalar ayarlarından `magnet` ve `.torrent` için Lexi'yi seçebilirsiniz.
</details>

<details>
<summary><b>Sürümdeki diğer dosyalar ne işe yarar?</b></summary>

`latest.yml` ve `.blockmap` dosyaları otomatik güncelleyici içindir. `*.tar.xz`, `*.7z`, `lexi-ffmpeg-*-build-recipe.zip` ve `SHA256SUMS.txt` ise programla birlikte gelen açık kaynaklı araçların (`aria2`, `GMP`, `FFmpeg`, `7-Zip`) lisansları gereği yayımlanan kaynak kodları ve doğrulama özetleridir.
</details>

### Destek, Lisans ve İletişim

Lexi Download Manager ücretsizdir ve reklam içermez. Geliştirme sürecine destek olmak isterseniz [Patreon](https://www.patreon.com/cw/LexiApps) veya [Buy Me a Coffee](https://buymeacoffee.com/lexiapps) üzerinden katkıda bulunabilirsiniz.

- **Discord:** [discord.gg/HN9eWThUn2](https://discord.gg/HN9eWThUn2)
- **Hata bildirimi ve sorular:** **lexiapps@protonmail.com** (veya uygulama içinde **Ayarlar -> Hakkında -> Sorun bildir**)
- **Lisans:** Uygulama ücretsiz yazılımdır (freeware); açık kaynaklı bileşenlerin lisansları **Ayarlar -> Hakkında -> Lisans ve üçüncü taraf bildirimleri** bölümündedir.

<div align="center"><sub>&copy; Lexi Apps</sub></div>
