![Snapix](docs/screenshots/cover.webp)

# Snapix

A light, free app to capture, annotate and record your screen. It waits quietly in the system tray and opens the moment you press a shortcut.

**English** | [Tiếng Việt](docs/readme/README.vi.md)

[![Download for Windows](https://img.shields.io/badge/Download-Windows-0A7F74?style=for-the-badge)](https://github.com/duckmartians/Snapix/releases/latest/download/Snapix-setup.exe)
[![Get it from Microsoft Store](https://img.shields.io/badge/Download-Microsoft%20Store-0067B8?style=for-the-badge)](https://apps.microsoft.com/detail/XP9CS49XB2VGCZ)
[![Download for Mac](https://img.shields.io/badge/Download-Mac-333333?style=for-the-badge)](#install)
[![Website](https://img.shields.io/badge/Website-duckspace.net-F27A1A?style=for-the-badge)](https://duckspace.net/snapix/)

[![Watch the intro video](docs/video-en.jpg)](https://www.youtube.com/watch?v=TQ6nhsYlNXU)

![Annotating a capture](docs/screenshots/annotate.webp)

## Install

| System | File |
| --- | --- |
| Windows 10 and 11, 64-bit | [Snapix-setup.exe](https://github.com/duckmartians/Snapix/releases/latest/download/Snapix-setup.exe) or [Microsoft Store](https://apps.microsoft.com/detail/XP9CS49XB2VGCZ) |
| macOS 13 or later, Apple chip (M1 and newer) | [Snapix-arm64.dmg](https://github.com/duckmartians/Snapix/releases/latest/download/Snapix-arm64.dmg) |
| macOS 13 or later, Intel chip | [Snapix-intel.dmg](https://github.com/duckmartians/Snapix/releases/latest/download/Snapix-intel.dmg) |

**Windows**

1. Download the installer and run it. No administrator rights are needed.
2. Open Snapix. It appears in the system tray.
3. Press **PrtSc** and drag over the part of the screen you want.

The installer is signed by DUCKMARTIANS. If Windows SmartScreen still shows a notice because the app is new, choose **More info**, then **Run anyway**.

**Mac**

1. Open the .dmg file and drag Snapix into **Applications**.
2. Open Snapix. The app is not notarized by Apple yet, so macOS blocks the first launch. Go to **System Settings, Privacy & Security** and click **Open Anyway**.
3. Allow **Screen Recording** when macOS asks, then open Snapix again. It waits in the menu bar.

## Features

**Capture**
- Region, full screen, active window, or the last region again.
- 3 or 5 second timer, so you can open a menu first.
- Magnifier with pixel coordinates and color code.
- Scrolling capture: you scroll, Snapix joins the pieces into one long image.

**Annotate**
- Rectangle, ellipse, arrow, line, pen, highlighter, text and numbered steps.
- Pixelate private details, or hide them under a solid shape: square, rounded, pill or oval.
- Zoom in up to 800% while you edit. The saved picture keeps its original size.
- Move, edit or delete anything you have drawn, with undo and redo.

**Erase**
- Quick eraser for plain backgrounds.
- AI eraser for photos: paint over an object and Snapix fills in what was behind it.

![AI eraser, before and after](docs/screenshots/erase.webp)

**Read text**
- Pull text out of any capture and copy it.

**Record**
- Record an area, a window or the full screen to MP4.
- Zoom in when you click. The view then glides after your pointer.
- Highlight every click and show the shortcuts you press. Text you type is never shown.
- Show or hide the pointer. Turn each of these on or off in Settings or on the recording bar.
- System sound and microphone, with pause and a countdown.

**Keep at hand**
- Pin a capture on top of other windows.
- Library with captures and videos, as a grid or a list.
- Light and dark themes that follow your system and its accent color.
- 16 languages.

## Screens

| Record | Scrolling capture |
| --- | --- |
| ![Record](docs/screenshots/record.webp) | ![Scrolling capture](docs/screenshots/scroll.webp) |
| **Read text** | **Pick a window** |
| ![Read text](docs/screenshots/text.webp) | ![Pick a window](docs/screenshots/window.webp) |
| **Capture** | **Library** |
| ![Capture page](docs/screenshots/capture.webp) | ![Library page](docs/screenshots/library.webp) |
| **Settings** | **Shortcuts** |
| ![Settings page](docs/screenshots/settings.webp) | ![Shortcuts](docs/screenshots/shortcuts.webp) |

## Default shortcuts on Windows

| Action | Keys |
| --- | --- |
| Capture region | PrtSc |
| Capture full screen | Ctrl + PrtSc |
| Capture active window | Shift + PrtSc |
| Repeat last region | Ctrl + Shift + PrtSc |
| Pin image from clipboard | Ctrl + Alt + V |
| Record video | Ctrl + Alt + R |
| Record full screen now | Ctrl + Alt + Shift + R |

You can change all of them in Settings. On a Mac the default keys are different: see them in Settings.

## Privacy

Captures, recordings, erasing and text reading are all processed on your computer. Nothing you capture is uploaded. Snapix goes online only to check for updates and to download the AI eraser or text reading data when you ask for it.

## Where things are saved

- Captures and videos: `Documents\Snapix`. You can pick another folder in Settings.
- Settings: `%APPDATA%\Snapix` on Windows, `~/Library/Application Support/Snapix` on a Mac.
- Optional AI and text reading data: `%LOCALAPPDATA%\Snapix` on Windows, the same folder as the settings on a Mac.

## Troubleshooting

- **PrtSc opens the Windows Snipping Tool.** In Windows Settings, go to Accessibility, Keyboard, and turn off the option that uses Print Screen to open screen capture. Or choose another shortcut in Snapix.
- **The AI eraser button is disabled.** Download its data in Settings first. It is a one-time download of about 216 MB.
- **The AI eraser says "LoadLibraryExW failed".** Your computer is missing the Visual C++ library. Since version 1.0.2 the installer includes it, so install the latest version over the old one.
- **A recording has no sound.** Your antivirus may ask before Snapix can use audio devices. Allow it, then record again.

## Contact

Website: [duckspace.net/snapix](https://duckspace.net/snapix/) | YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
