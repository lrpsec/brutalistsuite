# Third-party notices

Brutalist Suite by [LRPSEC](https://lrpsec.com/) is licensed under the [MIT license](LICENSE). It includes the following third-party components, each under its own license.

| Component | Used by | Copyright | License |
| --- | --- | --- | --- |
| Chakra Petch font (`ChakraPetch-Regular.ttf`) | Every app | Copyright 2018 The Chakra Petch Project Authors | SIL Open Font License 1.1, [Licenses/OFL.txt](Licenses/OFL.txt) |
| [epicycle](https://github.com/orreryarchive/epicycle) MP3 encoder | Brutalist Suite Recorder on Android | Copyright (c) 2026 Matt Croydon | MIT License, [Licenses/epicycle-LICENSE.txt](Licenses/epicycle-LICENSE.txt) |
| [dav1d](https://code.videolan.org/videolan/dav1d) 1.5.5 AV1 decoder (`dav1d.dll`) | Brutalist Suite Gallery on Windows, for AV1 video | Copyright © 2018-2025, VideoLAN and dav1d authors | BSD 2-Clause License, [Licenses/dav1d-COPYING.txt](Licenses/dav1d-COPYING.txt) |
| libwebp (`libwebp.dll`) | Brutalist Suite Gallery, Paint, Books and Files on Windows, to read WebP images | Copyright (c) 2010, Google Inc. | BSD 3-Clause License, [Licenses/libwebp-COPYING.txt](Licenses/libwebp-COPYING.txt) |

- Brutalist Suite uses the media decoders built into the operating system, with dav1d for AV1 video in Gallery on Windows.
- dav1d 1.5.5 is built unmodified with LLVM-MinGW. The DLL also contains small parts of the LLVM compiler-rt runtime (Apache License 2.0 with LLVM Exceptions) and of the mingw-w64 runtime (public domain / Zope Public License 2.1).
- The Android MP3 encoder is linked with the LLVM C++ runtime (libc++, Apache License 2.0 with LLVM Exceptions). MP3 recording on Windows uses the MP3 encoder built into Windows.
- No GPL or LGPL code is included.

The main license applies to Brutalist Suite itself; each third-party component remains under its own license.

All notices and license texts are also available together in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
