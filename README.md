# Convertible, by moss.

**Just say the word.** Convertible makes any video, photo, sound or PDF fit where it's going: smaller, trimmed, sound only, converted, or ready for Discord, WhatsApp or email. Type what you need in your own words, like "make the videos on my desktop small enough for Discord", and Convertible finds the files, shows you the plan and does it. Everything happens on your own computer. Nothing is uploaded.

This page is where Convertible is downloaded. Its own code is private; this repository only holds the releases and the notes below.

## Download

| | Download | Needs |
|---|---|---|
| **Convertible for Mac** | [Mac 0.6.1](https://github.com/TheFlamesOfFury/moss-releases/releases/tag/mac-v0.6.1) (`Convertible-0.6.1.dmg`) | macOS 26 or later, Apple-chip or Intel |
| **Convertible for Windows** | [Windows 0.6.0](https://github.com/TheFlamesOfFury/moss-releases/releases/tag/windows-v0.6.0) (`Convertible-Setup-0.6.0.exe`) | 64-bit Windows 10 (version 2004 or later) or Windows 11 |

Each release lists what's new and the file's SHA-256, so you can check your download. Convertible used to be called Moss; it updates an existing Moss in place, keeping your settings.

### What's new in 0.6: Just say the word
- **Chat.** Ask for what you need, the way you'd say it. Convertible finds the folder, even with a typo, shows the plan and makes the copies right there in the chat.
- **It follows the conversation.** Say "smaller still", "too blurry", "keep it as PNG" or "go". Days later, try "do it again" or "that task we did last week".
- **Smarter reading, built in.** It's a small reading model trained on 700,000 made-up requests, and it runs only on your computer.
- **Looks after you.** If a message sounds like someone's in trouble, Convertible answers carefully and points to real help.
- **New folders, neatly.** Say "make a folder called Beach Edits and put them in there". On Windows, batches also land together in their own folder.
- **Chats that stay.** Every chat is kept until you delete it, with search and Export as PDF.

### Installing on a Mac
Open the DMG and drag Convertible to Applications. Convertible isn't notarised yet, so the first time macOS stops it. Go to **System Settings → Privacy & Security** and click **Open Anyway** (you only need to do this once).

Convertible for Mac can update itself: switch on **Settings → Check for updates** (it's off until you do). If yours is still called Moss.app, it renames itself to Convertible the first time 0.6.1 opens.

### Installing on Windows
Run `Convertible-Setup-0.6.0.exe`. It updates an existing Moss or Convertible in place, keeping your settings, History and File Explorer entries. It installs for your Windows user only (no admin needed) and includes everything Convertible needs. Convertible isn't code-signed yet, so Windows may say "Windows protected your PC" or "unknown publisher": choose **More info → Run anyway**. Uninstall from **Settings → Apps**.

Convertible for Windows can check for updates once a day. It's off until you switch it on (on the welcome page or in Settings). Updates are signed, and the app checks the signature and the file before installing anything.

## Privacy, in short
- **Your files stay on your computer.** Convertible works on them there and saves the results next to the originals, or in a folder you choose.
- **Nothing is collected.** No accounts, ads, analytics or tracking.
- **Chat runs on your computer.** It reads what you type there, with its built-in reading model, and nothing you type is sent anywhere.
- **The update check is the only thing that goes online.** It's optional, and its request carries only the app's name and version number.

## Open-source software in Convertible
Convertible includes:
- **A separate helper program, FFmpeg**, for some file formats. It's built from source with **LAME** and **libwebp**, and on Windows also **Opus**, **libaom** and **zlib**. FFmpeg is used under the GNU LGPL; the others under their own permissive licences.
- **Chat's smarter reading.** It's a fine-tuned **all-MiniLM-L6-v2** model (Apache 2.0), run by Microsoft's **ONNX Runtime** 1.23.2 (MIT). It's the same model file on Mac and Windows.
- **On Windows: PDFsharp** 6.2.4 (MIT), for PDFs, and **.NET**.

Each licence is shipped with Convertible and shown in **Settings → Open-source software**.

The exact recipes used to build the FFmpeg helper are in [`source/`](source):
- **Mac:** [`source/scripts/build-ffmpeg.sh`](source/scripts/build-ffmpeg.sh), with the pinned source hashes in [`source/scripts/ffmpeg-hashes.env`](source/scripts/ffmpeg-hashes.env).
- **Windows (MSYS2 MINGW64):** [`source/Apps/Windows/build-ffmpeg.sh`](source/Apps/Windows/build-ffmpeg.sh).

They download the unmodified official source releases (checked by SHA-256) and build them without changes. You can rebuild the helper with them and swap it into Convertible: on a Mac it's `Convertible.app/Contents/Helpers/ffmpeg`, and on Windows it's `Helpers\ffmpeg.exe` in Convertible's install folder.
