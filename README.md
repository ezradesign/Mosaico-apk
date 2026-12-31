# Mosaico

**English** · [Español](README.es.md)

**Turn your Android tablet into a full PC.**

**[Download for Android](../../releases)** · [Website](https://mosaicodesktop.app/en/) · [Report a problem](../../issues)

[![Latest version](https://img.shields.io/github/v/release/ezradesign/Mosaico-apk?include_prereleases&label=version)](../../releases)
![Android 10 or later](https://img.shields.io/badge/Android-10%2B-3DDC84)
![No ads, no tracking](https://img.shields.io/badge/no%20ads-no%20tracking-0F5FC4)
![Works offline](https://img.shields.io/badge/works-offline-555)

![GIMP, LibreOffice Writer and the File Explorer open in windows on the Mosaico desktop](capturas/en/escritorio.webp)

Mosaico is a PC-style desktop environment that runs on top of Android, without replacing it.
You get a desktop, a taskbar, a Start menu and real windows that you can move, snap and maximize.
It comes with a File Explorer, a Task Manager, Settings and many built-in apps. **Android apps**,
**Linux apps** and **Windows programs (.exe)** all run at the same time, each in its own window and on the
same taskbar.

Designed for touch first, though a keyboard and mouse work too. No root and no PC needed.

## What's included

- **Desktop and taskbar**: Start with search, system tray, notification center, calendar with events and
  reminders, sticky notes and virtual desktops.
- **Real windows** for any Android app. Drag them with your finger, snap them to halves and quarters,
  maximize and minimize them. You can open several windows of the same app and see them all in Task view.
- **Quick settings**: Wi‑Fi, Bluetooth, airplane mode, battery saver, night light and per-app volume.
- **Built-in apps**: File Explorer (tabs, network folders, zip/7z/rar), Notepad, Photos with an editor, Drawing,
  Clock, Media Player, document and PDF viewer, Calculator, Snips, screen recording, Task Manager,
  Terminal and Store.
- **Windows programs**: double-tap an `.exe`, `.msi` or `.bat` file and it opens in a window. The first time,
  Mosaico sets up [Mosaico Engine](#mosaico-engine) and everything else it needs, with a progress bar. Programs with
  an installer (`setup.exe`) also work, with a shortcut in Start.
- **Linux**: Debian with a desktop, a terminal and its apps in windows, like WSL on Windows.
- **Copy and paste** text, images and files between Android, Linux and Windows.
- **Touch controls**: on-screen gamepad and keys for Linux and Windows programs, and four button sizes.
- **Status and fixes in one place**: Settings › Mosaico tells you whether everything is working. If Android
  turns something off, it shows you with a button to fix it. “Repair Mosaico” fixes what it can, and asks before it
  deletes or closes anything.
- **Updates**: Mosaico tells you when there is a new version, and one tap updates it together with
  Mosaico Engine. If you prefer, it can install updates on its own when the screen turns off.

| Linux and Windows programs together | File Explorer |
|---|---|
| ![GIMP for Linux and Notepad++ for Windows, each in its own window](capturas/en/ventanas.webp) | ![File Explorer with several files selected](capturas/en/archivos.webp) |
| **Store** | **Personalisation** |
| ![Mosaico Store with free programs](capturas/en/tienda.webp) | ![Settings with animated backgrounds](capturas/en/ajustes.webp) |

## Mosaico Engine

The part of Mosaico that runs Linux and Windows programs.

- **You only need to download Mosaico.** When you set up those programs, Mosaico installs Mosaico Engine, and Android
  may ask you to confirm. Android apps don't need it.
- **It builds on free projects by other people**, such as Debian, Wine, Hangover, Box64, FEX and PRoot. They are in the
  [list below](#third-party-software), with their licences.
- **`MosaicoEngine.apk`: no need to download it, Mosaico installs it.** It is in this repository so that Mosaico can
  find it, and you only need it to update a tablet with no internet. `MosaicoLinux.apk` is the same file under its
  previous name, for earlier versions.

## Pricing: free trial and one-time payment

- **14-day trial with everything included**, no sign-up and no card.
- **Mosaico Pro: €9.99**, one payment per tablet, VAT included, no subscription. Each licence covers the current major
  version. The [purchase page](https://mosaicodesktop.app/en/buy/) shows whether sales are open.
- **Free forever (basic mode)**: after the trial, without a licence, you keep the desktop, the taskbar,
  full-screen Android apps, your files and Settings. Nothing gets deleted.
- **The licence is checked offline.** You only need internet once, to buy it or redeem a code. After that
  it always works, even with no connection.

Pro adds windows, virtual desktops, window snapping, Linux, Windows programs and the Store. Everything is
managed in Settings › Mosaico › Activation.

## Privacy

- No ads, no analytics and no account.
- Mosaico never sends anything on its own. If something goes wrong, you can send a report: you read the
  whole thing before sending it and you decide. It doesn't include your name or device identifiers.
- The licence is tied to a code for the tablet that contains no personal data.

## How to install

1. On your tablet, download **[Mosaico.apk](Mosaico.apk)** or the latest version from [Releases](../../releases).
2. Open it and, if Android asks, allow installing apps from this source.
3. Open Mosaico and follow the setup wizard: on Android 11 or later, “Turn everything on automatically”
   sets up most of the permissions for you. You need Wi‑Fi for this step.
   After a restart, advanced windows come back when there's a Wi‑Fi network.
   No Wi‑Fi, or prefer not to use it? Tap “Not now” in “Advanced windows” and Mosaico offers you simpler windows,
   without Wi‑Fi. You usually need to restart once. On Android 10 you turn them on in Settings › Mosaico, and they
   aren't available on Android 12 and 17.
4. When Android asks which home screen to use, choose **Mosaico** and "Always".

**Requirements:** a tablet with Android 10 or later. It can be installed on a phone, but it isn't designed for one.
Recommended: Android 13 or later and 6 GB of RAM. Linux and Windows programs need a 64-bit ARM processor, which almost
every current tablet has.

**Free space:** Linux and Windows take up about 5.5 GB. We recommend having at least 8 GB free, because the programs you
install take up extra space. You can choose to install only what you need, and Android apps don't need any of this. On
our test tablet, setup took about 7 minutes; it depends on your Wi‑Fi and your tablet.

**Languages:** English and Spanish. Mosaico is in Spanish if your tablet is, and in English otherwise. You can change
it in Settings › Time & language.

**Want to stop using it?** Choose “Back to Android” in the Start power menu or in Settings › System. The taskbar
and windows go away, Mosaico helps you get your home screen back and nothing is deleted. You can also uninstall it from
there.

## Constantly updated

Mosaico is still changing, and the app lets you know about each new version (Settings › Updates).
What’s new in this beta:

- A single app: Mosaico Engine no longer has its own icon.
- A smoother joystick in games, and an Xbox gamepad for those that support it.
- The right button and the wheel of a mouse work as they should in Linux and Windows programs.
- Setup carries on where it was if you leave it unfinished.

## Known limits

- It has been tested on one real tablet, a Blackview Tab 16 Pro with Android 14, and on Android 10 to 17 emulators.
  Other brands may behave differently.
- Not every Windows program works, and the first one you open takes longer. The Store tells you how each one did.
- On Android 12, apps open in full screen, because that version has no free-form windows. Android 12L does.
- On Android 17, after a restart, windows have no title until advanced windows come back.
- On Android 11, the keyboard may look cut off if an app opened in full screen and then became a window. Maximize it
  to see the whole keyboard.

## Security

- Every version is signed by Mosaico, and Android rejects any update that doesn't carry that signature.
- Before installing a download, the updater checks that it's Mosaico and that it carries its signature.
- Only install Mosaico from this repository or from the app itself.

## Support

Something not working? In Mosaico, open Settings › Mosaico › **Report a problem**. You can also open an
issue in this repository.

Questions, ideas, or want to tell others how Mosaico runs on your tablet? Join the [Discussions](../../discussions).

If Mosaico is useful to you, a star on this page helps other people find it.

## Legal notice

© 2026 ezradesign. All rights reserved. Mosaico is proprietary software. This repository only publishes
the compiled APK, the release notes and these screenshots. Copying, modifying, redistributing or decompiling
the app without written permission is not allowed, except where the law or the licences of the open-source
components listed below allow it. For example, the LGPL lets you modify libVLC for your own use and reverse
engineer the app to debug those changes.

Mosaico is an independent project and **is not affiliated with, sponsored by or endorsed by Microsoft**.
Windows is a registered trademark of Microsoft Corporation. Android is a trademark of Google LLC.

## Third-party software

Mosaico includes these open-source libraries. The full licence texts are in the app, under
Settings › Mosaico › Third-party licence notices.

| Component | Licence |
|---|---|
| Fluent UI System Icons (Microsoft) | MIT |
| AndroidHiddenApiBypass (LSPosed) | Apache 2.0 |
| libadb-android (Muntashir Al-Islam) | Apache 2.0 |
| SPAKE2 for Android (Muntashir Al-Islam) | LGPL 3.0 |
| SMBJ | Apache 2.0 |
| Apache Commons Compress, IO, Codec and Lang | Apache 2.0 |
| XZ for Java | Public domain |
| junrar | UnRAR licence |
| Bouncy Castle | MIT |
| virglrenderer and libepoxy (in Mosaico Engine) | MIT |
| libVLC for Android (VideoLAN) | LGPL 2.1 or later |
| Kotlin standard library (JetBrains) | Apache 2.0 |

Mosaico **does not include** these programs, which belong to their authors. It downloads them separately, from where
they are published, when it sets up Linux and Windows or when you ask for them. Each one has its own licence:

| Program | Licence |
|---|---|
| Wine and Hangover | LGPL 2.1 |
| Box64 and FEX | MIT |
| Mesa and Turnip | MIT |
| proot and proot-distro | GPL |
| Debian and its packages | Various (free) |
| Termux and Termux:X11 (optional) | GPLv3 |
| Winlator (optional) | LGPL 2.1 |
