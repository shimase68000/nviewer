# NViewer

English | [日本語](README.ja.md)

A frameless image viewer for Windows.

Version: 0.21 (pre-release)

## Overview

- Shows images in a window without a frame. The window can also be placed partly off the screen.
- The window and the image inside it can be moved and zoomed separately.
- Steps through the images in a folder or an archive (zip / rar / 7z).
- Saves the current view (image, window position and size, image position, zoom and orientation) to a view state file (.nviewer), and restores it when the file is opened. (The view state file does not contain the image data itself.)

## Features

### Display

- Window without a frame, title bar or status bar
- Zoom the image (in 5% / 1% steps), move it, rotate it 90° left or right, and flip it vertically or horizontally
- Move the window (1 px / 10 px), and snap it to the edges of the monitor's work area (on multiple monitors, a setting lets it move across monitors)
- Fit the window to the image (SHIFT+0), and fit the image to the window height or width (SPACE+ALT+SHIFT+↑/↓/←/→)
- Fit to the screen height or width, and lock that state (F1). While locked, other images are shown with the same fit
- Mouse navigation mode (F3): while the fit to the screen is locked (F1), left and right clicks step through the images (left and right can be swapped)
- See-through display of transparent and semi-transparent areas (F8)
- Always on top (F12)
- Fill the backdrop (outside the window) with a single color (F9)
- Window frame (F4)
- Apply EXIF orientation (can be turned ON / OFF in the settings)

### Files

- Open: Open dialog (CTRL+O), drop, paste (CTRL+V), command-line argument
- Navigation: previous / next, 10, 20 and 50 images, first, last
- Tree navigation (F10): T1 / T3 also go through the images in subfolders and archives
- Archives: zip, rar (RAR4 and RAR5), 7z. Nested archives are supported
- Clipboard: copy (CTRL+C) and paste (CTRL+V) images
- Save image (CTRL+SHIFT+S): PNG, JPEG, or the original file as is (no re-encoding)
- Rename (F2), show in Explorer (CTRL+T2), reload (F5)

### View state files (.nviewer)

- CTRL+S saves the state of the current image to a file
- Opening the file in NViewer restores the state at the time it was saved

### Prefetch

- While the fit to the screen is locked (F1), the previous and next images are loaded in the background
- The memory limit for prefetch and the forward / backward ratio can be set

### Information

- Info panel (while the right SHIFT is held down; also shows a function key guide)
- Status window (F11)
- File info (I)

### Multiple instances

- Several NViewers can run at the same time

### Display language

- Japanese, English
- Other languages can be added with your own language files. `language\language.en.json` is made so that an AI can create a language file from it (give the file to an AI and ask it to translate it into your language)
- The default is Japanese. To switch to English, right-click and select Language → English

## Requirements

- Windows 10 / 11 (64-bit)
- .NET 10 Desktop Runtime ([download](https://dotnet.microsoft.com/download/dotnet/10.0); install the x64 ".NET Desktop Runtime")
- Image formats depend on the Windows Imaging Component (WIC) codecs
  - Supported out of the box: JPEG, PNG, BMP, GIF, TIFF, ICO
  - Need image extensions from the Microsoft Store: WebP, HEIC, AVIF, etc.
- For animated GIF / WebP, only the first frame is shown
- Password-protected archives and incomplete multi-part archives are not supported

## Download and start

1. Install the .NET 10 Desktop Runtime if it is not installed
2. Download the zip file from [Releases](../../releases)
3. Extract it to any writable folder (settings are saved there)
4. Run `NViewer.exe`

- There is no installer. The registry is not used. No file associations are made
- Settings are saved automatically to `settings.json` in the same folder as `NViewer.exe`
- To uninstall, delete the extracted folder

## Folder contents

| File / folder | Contents |
| --- | --- |
| NViewer.exe | Program |
| language\language.en.json | Language file (English) |
| settings.json | Settings (created on the first start) |
| LICENSE.txt | NViewer license |
| THIRD-PARTY-NOTICES.txt | Licenses of the libraries used |

## Main keys

| Key | Action |
| --- | --- |
| T1 / T3 | Previous image / next image |
| T2 | Open dialog |
| + / - | Zoom in / out (5% steps) |
| Left drag | Move the window |
| SPACE+left drag | Move the image inside the window |
| ALT+SHIFT+↑/↓ | Fit the height to the screen |
| ALT+SHIFT+←/→ | Fit the width to the screen |
| SPACE+ALT+SHIFT+↑/↓ | Fit the image height to the window |
| SPACE+ALT+SHIFT+←/→ | Fit the image width to the window |
| F1 | Lock / unlock the fit to the screen |
| F8 | See-through display ON / OFF |
| CTRL+0 | Return the image to its original size (100%) |
| SHIFT+0 | Fit the window to the image |
| ALT+0 | Return to the state and position when the image was opened |
| T7 / T9 | Rotate 90° left / right |
| CTRL+S | Save the view state |
| CTRL+SHIFT+S | Save the image |
| SHIFT+ESC | Exit |

T1–T9 are the numpad keys 1–9. Turn NumLock on for numpad operations.
See the [Quick guide](docs/quickstart.md) for basic operations and the [Manual](docs/manual.md) for all operations.

## Documents

- [Quick guide](docs/quickstart.md): basic operations
- [Manual (detailed)](docs/manual.md): all operations
- [Release notes](RELEASES.md)

## License

MIT License ([LICENSE.txt](LICENSE.txt))

The source code is planned to be published with v1.00.

Libraries used:

| Library | Version | License |
| --- | --- | --- |
| [SharpCompress](https://github.com/adamhathcock/sharpcompress) | 0.50.12 | MIT License |

The full license texts of the libraries are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
