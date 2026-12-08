# Moss

**Smaller files, right on your computer.** Moss makes any video, sound or photo fit where it's going: smaller, trimmed, sound only, converted, or ready for Discord, WhatsApp or email. Moss for Windows also does PDFs: make them smaller, pick and turn pages, combine them, or turn pages into photos and photos into a PDF. Everything happens on your own computer. Nothing is uploaded.

This page is where Moss is downloaded. Moss's own code is private; this repository only holds the releases and the notes below.

## Download

| | Download | Needs |
|---|---|---|
| **Convertible for Mac** (was Moss for Mac) | [Latest Mac release](https://github.com/TheFlamesOfFury/moss-releases/releases/tag/mac-v0.5.0) (`Convertible-0.5.0.dmg`) | macOS 26 or later, Apple-chip or Intel |
| **Convertible for Windows** (was Moss for Windows) | [Latest Windows release](https://github.com/TheFlamesOfFury/moss-releases/releases/tag/windows-v0.5.1) (`Convertible-Setup-0.5.1.exe`) | 64-bit Windows 10 (version 2004 or later) or Windows 11 |

Each release lists the file's SHA-256, so you can check your download.

### Installing on a Mac
From 0.5.0 Moss for Mac is called **Convertible**, by moss. Open the DMG and drag Convertible to Applications. Convertible isn't notarised yet, so the first time macOS stops it: go to **System Settings → Privacy & Security** and click **Open Anyway** (once).

Convertible for Mac can update itself: switch on **Settings → Check for updates** (off until you do). A Mac with Moss 0.4.6 is offered 0.5.0 as an update and keeps your settings; the app keeps its file name (`Moss.app`) but says Convertible inside. To have it named Convertible too, drag the new one from the DMG to Applications.

### Installing on Windows
From 0.5.0 Moss for Windows is called **Convertible**, by moss. Run `Convertible-Setup-0.5.1.exe`: it updates an existing Moss in place, keeping your settings. It installs for your Windows user only (no admin needed) and includes everything Convertible needs. Convertible isn't code-signed yet, so Windows may say "Windows protected your PC" or "unknown publisher": choose **More info → Run anyway**. Uninstall from **Settings → Apps**.

Convertible for Windows can check for updates once a day. It's off until you switch it on (on the welcome page or in Settings). Updates are signed, and the app checks the signature and the file before installing anything.

## Privacy, in short
- Your files stay on your computer. Moss works on them there and saves the results next to the originals (or in a folder you choose).
- No accounts, ads, analytics or tracking. Moss doesn't collect any data.
- "Type what you need" is understood on your computer. Nothing you type is sent anywhere.
- The only thing Moss ever asks the internet for is the optional update check, and that request carries only "Moss" and its version number.

## Open-source software in Moss
Moss includes a separate helper program, **FFmpeg**, for some file formats, built from source with **LAME**, **libwebp**, and on Windows also **Opus**, **libaom** and **zlib**. FFmpeg is used under the GNU LGPL; the others under their own permissive licences. Convertible for Windows also includes **PDFsharp** 6.2.4 (MIT) for PDFs. Each licence is shipped with Moss and shown in **Settings → Open-source software**.

The exact recipes used to build that helper are in [`source/`](source):
- Mac: [`source/scripts/build-ffmpeg.sh`](source/scripts/build-ffmpeg.sh) with the pinned source hashes in [`source/scripts/ffmpeg-hashes.env`](source/scripts/ffmpeg-hashes.env)
- Windows (MSYS2 MINGW64): [`source/Apps/Windows/build-ffmpeg.sh`](source/Apps/Windows/build-ffmpeg.sh)

They download the unmodified official source releases (checked by SHA-256) and build them without changes. You can rebuild the helper with them and swap it into Moss: on a Mac it's `Convertible.app/Contents/Helpers/ffmpeg`, on Windows `Helpers\ffmpeg.exe` in Convertible's install folder.
