<p align="center">
  <img src="assets/banner-1280x640-light.png#gh-light-mode-only" width="100%" alt="Brutalist Suite: a suite of minimal apps for desktop and mobile">
  <img src="assets/banner-1280x640-dark.png#gh-dark-mode-only" width="100%" alt="Brutalist Suite: a suite of minimal apps for desktop and mobile">
</p>

<h1 align="center">Brutalist Suite</h1>

<p align="center"><strong>A suite of minimal apps for desktop and mobile.</strong></p>

<p align="center">
  <a href="https://brutalistsuite.lrpsec.com/">Website</a> ·
  <a href="https://github.com/lrpsec/brutalistsuite/releases">Releases</a> ·
  <a href="#apps">Apps</a> ·
  <a href="https://brutalistsuite.lrpsec.com/privacy-policy/">Privacy Policy</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="LICENSE">License</a>
</p>

Brutalist Suite by [LRPSEC](https://lrpsec.com/) is a free and open source suite of minimal apps under the [MIT license](LICENSE). This repository contains the documentation, and the downloads will be available with version 1.0 on [Releases](https://github.com/lrpsec/brutalistsuite/releases). The application source code will be published later.

## Principles

- **Free and open source.** Every app is free, under the [MIT license](LICENSE).
- **No ads and no tracking.** The apps collect no personal data, usage metrics or crash reports.
- **Offline by design.** Your files stay on your device, and the apps work without an internet connection.
- **Seven languages.** Deutsch, English, Español, Français, Italiano, Português (Brasil) and Português (Portugal).
- **One look.** Chakra Petch type, thick square borders, and a light or dark theme. Camera uses the light theme.

## Apps

Version 1.0 includes 12 apps for Windows, including Games, and 13 apps for Android, including Home and Keyboard.

| # | App | Platforms | What it does |
| --- | --- | --- | --- |
| 01 | Brutalist Suite Books | Windows · Android | Reads books, with covers, search, favorites, one or two pages and full screen. Remembers the last page. |
| 02 | Brutalist Suite Calculator | Windows · Android | Scientific calculator with memory, degrees and radians. |
| 03 | Brutalist Suite Calendar | Windows · Android | Calendar with year, month, week, day and list views and event reminders. |
| 04 | Brutalist Suite Camera | Windows · Android | Takes photos and records videos. Uses the light theme. |
| 05 | Brutalist Suite Clock | Windows · Android | Alarms and reminders, a timer and a stopwatch. |
| 06 | Brutalist Suite Files | Windows · Android | Browses and manages files, with previews and search, and opens each file in its matching app. |
| 07 | Brutalist Suite Gallery | Windows · Android | Shows images and plays videos, with editing, filters, sorting, search, favorites, slideshow and full screen. |
| 08 | Brutalist Suite Games | Windows | Launches installed games. Import a folder, add games, search, sort, rename, mark favorites, and switch between list and grid views. |
| 09 | Brutalist Suite Home | Android | Home screen launcher with a clock, favorite applications, a dock, a searchable list or grid of applications, hidden applications and a wallpaper. |
| 10 | Brutalist Suite Keyboard | Android | Offline keyboard with layouts for all seven languages, long-press accents, symbols and optional emoji. |
| 11 | Brutalist Suite Music | Windows · Android | Plays music with a waveform seek bar, playlists and favorites. |
| 12 | Brutalist Suite Notes | Windows · Android | Plain text notes that save automatically, with search, sorting and favorites. |
| 13 | Brutalist Suite Paint | Windows · Android | Drawing and painting app that opens existing images or starts with a new picture. |
| 14 | Brutalist Suite Recorder | Windows · Android | Records sound and shows a waveform. Choose FLAC or MP3 in Settings. |

Brutalist Suite Cinema and Brutalist Suite Maps are coming soon.

## Supported file types

| App | File types |
| --- | --- |
| Gallery | Images: `jpg`, `jpeg`, `png`, `gif`, `webp`. Video: `mp4`, `webm`, `mkv`. |
| Music | `flac`, `mp3` |
| Books | `epub`, `pdf` |
| Notes | `txt` |
| Paint | Opens `png`, `jpg`, `jpeg`, `webp`. Saves `png`, `jpg`. |
| Recorder | `flac`, `mp3` |
| Camera | Photos: `png`, `jpg`. Video: `mp4`. |
| Files | All files. Opens each file in its matching app. |

## Downloads

Version 1.0 has not been released yet. The following downloads will arrive with 1.0 on [GitHub Releases](https://github.com/lrpsec/brutalistsuite/releases).

| File | Contents |
| --- | --- |
| `BrutalistSuite-Setup.exe` | Windows installer for all 12 Windows apps. Choose which apps to install. |
| `BrutalistSuite-Linux.zip` | Linux bundle. |
| `BrutalistSuite-Android.zip` | Android bundle containing the Android apps. |
| `BrutalistSuite-Games-Setup.exe` | Standalone Windows installer for Brutalist Suite Games. |
| `BrutalistSuite-Home.apk` | Standalone Android package for Brutalist Suite Home. |
| `BrutalistSuite-Keyboard.apk` | Standalone Android package for Brutalist Suite Keyboard. |
| `SHA256SUMS.txt` | SHA-256 checksums of the downloads. |

Linux AppImages will follow after 1.0.

GitHub also adds two automatic archives to each release, labeled "Source code". While this repository contains only the documentation, those archives contain only the documentation and images in this repository. To install the apps, download one of the files listed above.

## Requirements

- **Windows:** Windows 10 or 11, 64-bit, with Microsoft .NET Framework 4.8 or newer (included in current Windows 10 and 11).
- **Android:** Android 8.0 (API 26) or newer.

## Installation

### Windows

Run `BrutalistSuite-Setup.exe`. On the components page, all apps are selected; clear the checkbox of any app you do not want. To install only Games, you can run `BrutalistSuite-Games-Setup.exe`.

The Windows installers are not code-signed, so Windows SmartScreen may show "Windows protected your PC". First [verify the download](#verification). If the checksum matches and you downloaded the file from this repository's Releases page, click "More info", then "Run anyway".

To make a Brutalist Suite app the default for a file type, use Windows Settings, then Default apps. WEBM video on Windows may need Microsoft's media extensions.

### Linux

Download `BrutalistSuite-Linux.zip` and extract it.

### Android

Extract `BrutalistSuite-Android.zip` and open the APK file of each app you want to install. Home and Keyboard can also be installed from their standalone APK files. The first time, Android asks you to allow "Install unknown apps" for the browser or file manager you use to open the APK.

After installing Home, select it as the default home app in Android settings. After installing Keyboard, enable it in Android's keyboard settings and select it as your keyboard.

## Verification

Every release will include `SHA256SUMS.txt` on the [Releases](https://github.com/lrpsec/brutalistsuite/releases) page. Check a file before you install it, replacing `<file>` with the name of the downloaded file:

```powershell
# Windows (PowerShell)
Get-FileHash -Algorithm SHA256 .\<file>
```

```bash
# Linux or macOS
sha256sum <file>
```

Compare the result with the checksum listed for that file in `SHA256SUMS.txt`. The two must be identical. On macOS, you can also use `shasum -a 256 <file>`.

## Documentation

- [Changelog](CHANGELOG.md)
- [Privacy Policy](PRIVACY.md), also available on the [website](https://brutalistsuite.lrpsec.com/privacy-policy/)
- [Security](SECURITY.md)
- [Third-party notices](THIRD-PARTY-NOTICES.md)

For bugs and suggestions, open a [GitHub issue](https://github.com/lrpsec/brutalistsuite/issues/new/choose). For other questions, email [brutalistsuite@lrpsec.com](mailto:brutalistsuite@lrpsec.com). Report security vulnerabilities privately by email, as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE), (C) 2027 [LRPSEC](https://lrpsec.com/). Third-party components remain under their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

<p align="center">
  <sub><a href="https://brutalistsuite.lrpsec.com/">brutalistsuite.lrpsec.com</a> · <a href="mailto:brutalistsuite@lrpsec.com">brutalistsuite@lrpsec.com</a> · <a href="https://lrpsec.com/">lrpsec.com</a></sub>
</p>
