# OmniTV downloads

Every link below always points at the newest build.

| Platform | Download | Notes |
| --- | --- | --- |
| Android phone / tablet, Fire TV, Google TV | [OmniTV.apk](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV.apk) | Rebuilt automatically on every change. Allow installs from unknown sources, then open the file. |
| Mac (Apple silicon) | [OmniTV-mac.dmg](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV-mac.dmg) | Uploaded after each Mac build. Not notarised yet: right-click the app, choose Open the first time. |
| Windows 10 / 11 (64-bit) | [OmniTV-windows-setup.exe](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV-windows-setup.exe) or [OmniTV-windows.zip](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV-windows.zip) | Built nightly. The installer is not code-signed yet, so Windows SmartScreen asks for confirmation (More info, then Run anyway). Uses the built-in web player; the native player is Mac only for now. |
| LG TV (webOS) | [OmniTV-webos.ipk](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV-webos.ipk) | Rebuilt on every change. Install with the LG developer tools (`ares-install`) on a TV in Developer Mode. |
| Samsung TV (2018 or newer) | [OmniTV-samsung.wgt](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV-samsung.wgt) | [Step-by-step guide](INSTALL_SAMSUNG.md). Rebuilt on every change. Put the TV in Developer Mode, open [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) on a computer or phone, pick the TV and choose this file: it signs and installs it. With Samsung's own tools, use the [unsigned app folder](https://github.com/stylianosc/omnitv-downloads/releases/latest/download/OmniTV-samsung-unsigned.zip). |
| iPhone / iPad | not a download | Apple only allows installing through TestFlight or the App Store, which need an Apple Developer account. Not published yet. |

`latest.json` and `latest.json.sig` are the signed update notice the apps check; they are not meant to be opened by hand.

## Redistribution (Apps2Samsung)

`OmniTV-samsung.wgt` is proprietary freeware published by its author, Stylianos Charalampous, who grants permission for redistribution in the Apps2Samsung community catalog. It includes no built-in channels, movies, or playlists.
