# Ambero for Windows — downloads

Official download mirror for **Ambero**, a fast IPTV player for your own Xtream Codes
subscription.

Ambero is a player only: it does not provide, host or stream any channel or content.
Channel availability, quality and legality depend on your provider.

[![Latest release](https://img.shields.io/github/v/release/AnwerAbdelkadir/Ambero-Downloads?label=latest%20release)](https://github.com/AnwerAbdelkadir/Ambero-Downloads/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/AnwerAbdelkadir/Ambero-Downloads/total)](https://github.com/AnwerAbdelkadir/Ambero-Downloads/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0A0A0E)

## Download

➡️ **[Get the latest Windows installer](https://github.com/AnwerAbdelkadir/Ambero-Downloads/releases/latest)**

- Windows 10 / 11, 64-bit
- One `Ambero-<version>-Setup.exe` per release
- Free and ad-free on Windows; you sign in with your own provider

### Install

1. Download the `Ambero-<version>-Setup.exe` from the latest release.
2. Run it. SmartScreen may show **"Unknown publisher"** because the installer is not
   code-signed yet — choose **More info → Run anyway**.
3. The installer is per-user (`%LOCALAPPDATA%\Programs\Ambero`) and needs no administrator
   rights.
4. Open Ambero from the Start Menu and add your provider (server URL, username, password).

### Updates

Ambero checks for a new Windows build at most once a day and offers the download link.
You can also check manually: **Settings → About → Check for updates**.
Installing a newer Setup upgrades the app in place and keeps your profiles.

### Uninstall

Windows Settings → Apps → Ambero → Uninstall.
Your profiles, favourites and history stay in `%APPDATA%\Ambero`; delete that folder only if
you want to remove them as well.

## Android

The Android app (phones and Android TV, same build) is on Google Play:

https://play.google.com/store/apps/details?id=com.ambero.iptv

Mobile builds are ad-supported with an optional temporary ad-free window.

## Checksums

The in-app updater reads `version.json`, which carries the SHA-256 of the latest installer:

https://raw.githubusercontent.com/AnwerAbdelkadir/Ambero-Downloads/main/version.json

Verify a download in PowerShell:

```powershell
Get-FileHash .\Ambero-1.0.5-Setup.exe -Algorithm SHA256
```

## Privacy

https://github.com/AnwerAbdelkadir/Ambero-Privacy-Policy/blob/main/privacy-policy.md

## Support

Open an issue: https://github.com/AnwerAbdelkadir/Ambero-Downloads/issues

Please never post your provider URL, username or password in an issue.
