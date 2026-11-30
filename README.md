# Light_torrent

A lightweight torrent client for Windows. No ads, no telemetry😊

[![Latest version](https://img.shields.io/github/v/release/AccidentalHarakiri/Light-torrent_releases?label=version)](https://github.com/AccidentalHarakiri/Light-torrent_releases/releases/latest)
[![Release date](https://img.shields.io/github/release-date/AccidentalHarakiri/Light-torrent_releases?label=released)](https://github.com/AccidentalHarakiri/Light-torrent_releases/releases/latest)

![Light_torrent main window](Screenshot/Main.png)

## Why Light_torrent

- **Small:** the installer is under 5 MB.
- **Light:** about 11 MB of RAM when minimized to the tray.
- **Updates itself:** only updates signed by the developer are installed.

## Download

**[Download the latest version](https://github.com/AccidentalHarakiri/Light-torrent_releases/releases/latest)** — on that page, under
"Assets", click the file ending in `-setup.exe`. The release page also lists what's new, the file's SHA-256
and a VirusTotal check link.

Windows 10 and 11, 64-bit. Installs for all users of the computer (asks for administrator
rights). After that the app updates itself: it shows a "New version available" window, and only
updates signed by the developer are installed.

All versions are on the [Releases](https://github.com/AccidentalHarakiri/Light-torrent_releases/releases) page.

## Screenshots

| Adding a torrent | Files of a torrent |
|---|---|
| ![Add dialog with folder tree and per-file priority](Screenshot/add.png) | ![Files tab](Screenshot/files.png) |
| **Settings** | **Statistics** |
| ![Settings, Speed & network tab](Screenshot/settings.png) | ![Statistics](Screenshot/stats.png) |

## "Windows protected your PC"

The installer is not signed with a paid certificate, so Windows may show this window on first
launch. Click **"More info" → "Run anyway"**.

To make sure the file has not been tampered with, compare its SHA-256 with the one on the release page.
In PowerShell, in the folder with the downloaded file:

```
Get-FileHash .\Light_torrent_*_x64-setup.exe -Algorithm SHA256
```

## What it doesn't do

- No ads, pop-ups or "special offers".
- No telemetry: nothing about you or your downloads is collected or sent. Apart from torrents, the app only
  checks this repository for updates.
- Installs nothing else: no toolbars, no bundled software.
- Doesn't start with Windows unless you turn it on in Settings.

## Security

Found a vulnerability? Please report it privately as described in [SECURITY.md](SECURITY.md).

## License

The app is free; the source code is closed. Licenses of the open-source libraries it uses are in
the app: Settings → "Licenses".

## Suggestions

Have suggestions? Let’s discuss) The client is still in development.
