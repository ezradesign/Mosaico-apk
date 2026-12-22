# Mosaico

> [!WARNING]
> **Do not install this version (0.3.0-alpha364).** It has a bug in the Recycle Bin of the File Explorer: pressing Ctrl+A and then Delete inside the Recycle Bin can permanently delete the files of the folder you had open before, not the ones in the Bin. If you already have it, do not use the Recycle Bin until the new beta is out. To be told when it is ready, press «Let me know when it’s out» on [mosaicodesktop.app](https://mosaicodesktop.app/en/).

**English** · [Español](README.es.md)

**Turn your Android tablet into a full PC.**

[![Latest version](https://img.shields.io/github/v/release/ezradesign/Mosaico-apk?include_prereleases&label=version)](../../releases)
![Android 10 or later](https://img.shields.io/badge/Android-10%2B-3DDC84)
![No ads, no tracking](https://img.shields.io/badge/no%20ads-no%20tracking-0F5FC4)
![Works offline](https://img.shields.io/badge/works-offline-555)

Mosaico is a Windows 11-style desktop environment that runs on top of Android, without replacing it.
You get a desktop, a taskbar, a Start menu and real windows that you can move, snap and maximize.
It comes with a File Explorer, a Task Manager, Settings and many built-in apps. **Android apps**,
**Linux apps** and **Windows programs (.exe)** all run at the same time, each in its own window and on the
same taskbar.

Designed for touch first, though a keyboard and mouse work too. No root and no PC needed.

![Mosaico desktop](capturas/escritorio.png)

## What's included

- **Desktop and taskbar**: Start with search, system tray, notification center, calendar and virtual
  desktops.
- **Real windows** for any Android app. Drag them with your finger, snap them to halves and quarters,
  maximize and minimize them. You can open several windows of the same app and see them all in Task View.
- **Quick Settings**: Wi‑Fi, Bluetooth, airplane mode, battery saver, night light and per-app volume.
- **Built-in apps**: File Explorer (tabs, network folders, zip/7z/rar), Notepad, Photos with an editor, Paint,
  Clock, Media Player, document and PDF viewer, Calculator, Snipping, screen recording, Task Manager,
  Terminal and Store.
- **Windows programs**: double-tap an `.exe`, `.msi` or `.bat` file and it opens in a window. The first time,
  Mosaico sets up everything it needs on its own, with a progress bar.
- **Linux**: Debian with a desktop, a terminal and its apps in windows, like WSL on Windows.
- **Status and fixes in one place**: Settings › Mosaico tells you whether everything is working. If Android
  turns something off, it shows you with a button to fix it.
- **Automatic updates**: they install on their own when the screen is off, and you can roll back to an
  earlier version without losing your settings.

| Quick Settings | Windows programs | Updates |
|---|---|---|
| ![](capturas/configuracion-rapida.png) | ![](capturas/programas-de-windows.png) | ![](capturas/actualizaciones.png) |

## Pricing: free trial and one-time payment

- **14-day trial with everything included**, no sign-up and no card.
- **Mosaico Pro: €14.99, one-time payment, VAT included.** One license per tablet. No subscription.
- **Free forever (basic mode)**: after the trial, without a license, you keep the desktop, the taskbar,
  full-screen Android apps, your files and Settings. Nothing gets deleted.
- **The license is checked offline.** You only need internet once, to buy it or redeem a code. After that
  it always works, even with no connection.

Pro adds windows, virtual desktops, window snapping, Linux, Windows programs and the Store. Everything is
managed in Settings › Mosaico › Activation.

## Privacy

- No ads, no analytics and no account.
- Mosaico never sends anything on its own. If something goes wrong, you can send a report: you read the
  whole thing before sending it and you decide. It doesn't include your name or device identifiers.
- The license is tied to a code for the tablet that contains no personal data.

## How to install

1. On your tablet, download **[Mosaico.apk](Mosaico.apk)** or the latest version from [Releases](../../releases).
2. Open it and, if Android asks, allow installing apps from this source.
3. Open Mosaico and follow the setup wizard: a single button gets all the permissions ready. You only need
   Wi‑Fi this one time.
4. When Android asks which home screen to use, choose **Mosaico** and "Always".

**Requirements:** Android 10 or later. Recommended: Android 12 or later and 6 GB of RAM. Windows programs
need a 64-bit ARM processor, which almost every current tablet has.

**Language:** For now, the Mosaico interface is only available in Spanish.

## Constantly updated

New versions of Mosaico come out every few days, and the app lets you know about each one
(Settings › Updates). Latest changes:

- Mosaico Pro license with a 14-day trial, checked offline.
- Simpler Settings › Mosaico: status at the top with fix buttons, and the technical options under
  "Advanced options".
- Report a problem: you read the report before sending it, and there are no analytics.
- When you open a window that's on another virtual desktop, Mosaico switches to that desktop.
- Windows keep working after the tablet restarts, even with no Wi‑Fi.

Coming next:

- One-tap installation of Windows programs that use an installer (`setup.exe`), with a shortcut in Start.
- On-screen gamepad and keyboard for games, with a profile for each game.
- A Store of free Windows and Linux programs that install in one tap.

## Security

- Every version is signed by Mosaico, and Android rejects any update that doesn't carry that signature.
- Before installing a download, the updater checks that it's Mosaico and that it carries its signature.
- Only install Mosaico from this repository or from the app itself.

## Support

Something not working? In Mosaico, open Settings › Mosaico › **Report a problem**. You can also open an
issue in this repository.

## Legal notice

© 2026 ezradesign. All rights reserved. Mosaico is proprietary software. This repository only publishes
the compiled APK, the release notes and these screenshots. Copying, modifying, redistributing or decompiling
the app without written permission is not allowed.

Mosaico is an independent project and **is not affiliated with, sponsored by or endorsed by Microsoft**.
Windows is a registered trademark of Microsoft Corporation. Android is a trademark of Google LLC.

## Third-party software

Mosaico includes these open-source libraries. The full license texts are in the app, under
Settings › Mosaico › Third-party license notices.

| Component | License |
|---|---|
| Fluent UI System Icons (Microsoft) | MIT |
| AndroidHiddenApiBypass (LSPosed) | Apache 2.0 |
| libadb-android (Muntashir Al-Islam) | Apache 2.0 |
| SPAKE2 for Android (Muntashir Al-Islam) | LGPL 3.0 |
| SMBJ | Apache 2.0 |
| Apache Commons Compress, IO, Codec and Lang | Apache 2.0 |
| XZ for Java | Public domain |
| junrar | UnRAR license |
| Bouncy Castle | MIT |
| libVLC for Android (VideoLAN) | LGPL 2.1 or later |
| Kotlin standard library (JetBrains) | Apache 2.0 |

Mosaico **does not include** these programs. If the user asks for them, it downloads them separately from
their official sources, and each one is governed by its own license:

| Program | License |
|---|---|
| Wine and Hangover | LGPL 2.1 |
| Box64 and FEX | MIT |
| Mesa and Turnip | MIT |
| proot and proot-distro | GPL |
| Debian and its packages | Various (free) |
| Termux and Termux:X11 (optional) | GPLv3 |
| Winlator (optional) | LGPL 2.1 |
