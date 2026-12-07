# NViewer Manual (detailed)

English | [日本語](manual.ja.md)

For: NViewer version 0.21

See the [README](../README.md) for download and start, and the [Quick guide](quickstart.md) for basic operations.

## Contents

- [Requirements](#requirements)
- [How keys are written in this document](#how-keys-are-written-in-this-document)
- [Open an image](#open-an-image)
- [View the previous and next image files](#view-the-previous-and-next-image-files)
- [Rotate and flip](#rotate-and-flip)
- [Window and image operations](#window-and-image-operations)
- [Fit to the screen](#fit-to-the-screen)
- [Function keys](#function-keys)
- [See-through display](#see-through-display)
- [Fill the backdrop (outside the window)](#fill-the-backdrop-outside-the-window)
- [Window frame](#window-frame)
- [Always on top](#always-on-top)
- [Reload](#reload)
- [Information](#information)
- [Rename](#rename)
- [Copy and paste](#copy-and-paste)
- [View state files](#view-state-files)
- [Save image](#save-image)
- [Prefetch](#prefetch)
- [Multiple instances](#multiple-instances)
- [Right-click menu](#right-click-menu)
- [Display language](#display-language)
- [Settings file](#settings-file)
- [Notes](#notes)

## Requirements

- Windows 10 / 11 (64-bit)
- .NET 10 Desktop Runtime
- Image formats that can be shown:
  - Out of the box: JPEG, PNG, BMP, GIF, TIFF, ICO
  - Need image extensions from the Microsoft Store: WebP, HEIC, AVIF, etc.
- For animated GIF / WebP, only the first frame is shown.
- Archives: zip, rar, 7z. Password-protected archives and multi-part archives are not supported.

## How keys are written in this document

- Keys pressed together are joined with + (example: ALT+SHIFT+↑).
- Arrow keys are written ↑/↓/←/→, and function keys F1–F12.
- T1–T9 are the numpad keys 1–9. Turn NumLock on for numpad operations. Where either the numpad or the number keys on the top row can be used, the keys are written 0–9.
- "/" means press one of them (example: SHIFT+T1/T3 means SHIFT+T1 or SHIFT+T3).
- ALT+SPACE → N means press N after ALT+SPACE.

## Open an image

At start, a gray initial screen appears. Open an image in one of these ways.

| Operation | Description |
| --- | --- |
| Drop | Drop a file or folder on the window (if several are dropped, the first one) |
| CTRL+O / T2 / right-click → "Open..." | Open dialog |
| CTRL+V | Paste a copied image and open it (see "Copy and paste") |
| "Open with" | Open in NViewer from Explorer |

| What is opened | What is shown |
| --- | --- |
| Image file | That image |
| Folder | The first image in the folder, in file name order (ascending) |
| Archive (.zip / .rar / .7z) | The first image in the archive (including images in nested archives), in file name order (ascending) |
| View state file (.nviewer) | The view at the time it was saved is restored |

- Images are shown at original size (100%) at the center of the monitor. If an image does not fit on the screen, it is reduced.\
When a view state file is opened, the saved zoom, position and orientation are used.
- If the first image in a folder or archive cannot be read, images are skipped until one can be read.

### Open dialog

- The dialog opens the folder that contains the current file (for an image in an archive, the archive).
- To open a folder, go to that folder and do one of the following. The first image in the folder is shown.
  - Press the "Open this folder" button.
  - Press "Open" while the file name box still shows "(open the first image in this folder)".

### Initial screen

- It appears where the initial screen was when NViewer last exited. On the first start, it appears at the center of the monitor with the mouse cursor.

## View the previous and next image files

<img src="images/numpad.svg" width="420" alt="Numpad keys">

| Key | Action |
| --- | --- |
| T1 / T3 | Go to the previous image / next image |
| SHIFT+T1/T3 | Go back / forward 10 images |
| PAGEUP / PAGEDOWN | Go back / forward 20 images |
| SHIFT+PAGEUP/PAGEDOWN | Go back / forward 50 images |
| HOME / END | Go to the first image / last image |
| T2 | Open dialog |
| CTRL+T2 | Open the location of the file or archive in Explorer |

- Navigation uses the images in the same folder or the same archive.
- Files are in file name order (ascending).
- At the end of the order, it goes no further.
- Images that cannot be read are skipped.
- The setting "Swap previous/next on T1 and T3" swaps the actions of T1 / T3.

### Tree navigation (F10)

F10 turns tree navigation ON / OFF. When it is ON, T1 / T3 also go through the images in subfolders and archives.

- The starting folder is the folder of the image shown when it was turned ON (for an image in an archive, the folder that contains the archive). When an image is opened while it is ON, the folder of that image becomes the starting folder. When a folder is opened, that folder becomes the starting folder.
- Navigation goes down from the starting folder. It does not go to folders above the starting folder.
- The order is the same as in Explorer (folders first, then files, each in file name order (ascending)). For an archive, the images in it are shown in order.
- When T1 goes back into a folder or archive, the last image in it is shown.
- Folders and archives with no images are skipped. Hidden folders, system folders, symbolic links and junctions are not entered.
- The position display, SHIFT+T1/T3, PAGEUP/PAGEDOWN, HOME/END and prefetch work only within the folder (or archive) of the current image.
- When a folder is opened while it is ON, the first image in tree navigation order is shown (even if the folder itself contains no images).
- The ON / OFF state is saved in the settings file (`settings.json`) and carried over to the next start.

## Rotate and flip

| Key | Action |
| --- | --- |
| T7 / T9 | Rotate 90° left / right |
| T8 | Flip vertically |
| T4 / T6 | Flip horizontally |
| T5 | Return to the original orientation (the orientation when loaded) |

## Window and image operations

The window and the image inside it can be moved separately.

### Move

| Operation | Description |
| --- | --- |
| Mouse drag | Move the window (it can also be placed off the screen) |
| ↑/↓/←/→ | Move the window in 10 px steps |
| CTRL+↑/↓/←/→ | Move the window in 1 px steps |
| SHIFT+↑/↓/←/→ | Snap the window to the screen edge |
| SPACE+mouse drag | Move the image inside the window |
| SPACE+↑/↓/←/→ | Move the image inside the window in 10 px steps |
| SPACE+CTRL+↑/↓/←/→ | Move the image inside the window in 1 px steps |
| SPACE+SHIFT+↑/↓/←/→ | Snap the image inside the window to the window edge |

- On multiple monitors, when the setting "SHIFT+↑/↓/←/→ moves across monitors" is on, pressing the key again moves the window to the edge of the next monitor.

### Size

- Drag the window frame to resize the window.
- The maximum window size is 10000 px. With the setting "Remove the window size limit", the maximum is 32767 px.

### Zoom

| Key | Action |
| --- | --- |
| + / - | Zoom in / out (5% steps) |
| + / - while holding CTRL | Zoom in / out (1% steps) |
| + / - while holding SPACE | Zoom the image inside the window in / out (5% steps) |
| + / - while holding SPACE+CTRL | Zoom the image inside the window in / out (1% steps) |

- The range is 5–1000%.
- The window grows and shrinks with the image. After the window frame is dragged or the image is zoomed while holding SPACE, the window size stays the same and only the image inside changes. CTRL+0 / ALT+0 / SHIFT+0 or opening an image returns to the state where the window grows and shrinks with the image.

### Fit the window and the image to each other

| Key | Action |
| --- | --- |
| SHIFT+0 | Fit the window to the image |
| SPACE+ALT+SHIFT+↑/↓ | Fit the image height to the window height |
| SPACE+ALT+SHIFT+←/→ | Fit the image width to the window width |

### Undo

| Key | Action |
| --- | --- |
| CTRL+0 | Return to original size (100%). The window also follows the image size |
| ALT+0 | Return to the initial state (state, position and orientation when the image was opened) |

### Minimize and exit

| Key | Action |
| --- | --- |
| ALT+SPACE → N | Minimize |
| ALT+ESC | Send the window to the back |
| SHIFT+ESC | Exit |

## Fit to the screen

| Key | Action |
| --- | --- |
| ALT+SHIFT+↑/↓ | Fit the height to the screen |
| ALT+SHIFT+←/→ | Fit the width to the screen |
| F1 | Lock / unlock the fit made above |
| F3 | Mouse navigation mode (only while locked with F1) |

### Keeping the fit

After fitting to the screen width or height, the fit is kept for the operations in the table below (when the setting "Keep the screen fit with T1/T2/T3" is on). Moving the image or an operation that cannot keep the fit cancels it. To keep it, lock it with F1.

| Operation | Fit to the screen |
| --- | --- |
| Viewing the previous and next image files (T1 / T3, etc.), opening an image with T2 | Kept. The new image is also fitted to the screen |
| F2, I, CTRL+S, CTRL+C, CTRL+SHIFT+S, CTRL+T2 | Kept |
| F4 / F8 / F9 / F11 / F12, ALT+ESC, ALT+SPACE → N | Kept |
| Keys with no action assigned | Kept |
| Canceling the dialog of CTRL+O or right-click "Open..." | Kept |
| F1 | Locked |

- While fitted, the status window and the info panel show "Height fit" / "Width fit" ("Height locked" / "Width locked" when locked with F1).

### Lock (F1)

- Press F1 while fitted to the screen to lock the fit. Press F1 again to unlock.
- Operations that cannot keep the locked fit are restricted (zoom, moving the image, etc.).

### Mouse navigation mode (F3)

Press F3 while locked with F1 to enter mouse navigation mode, where mouse clicks step through the images. Press F3 or F1 again to end the mode.

| Operation | Description |
| --- | --- |
| Left click | Next image |
| Right click | Previous image |

- In mouse navigation mode, left and right clicks go to the next and previous images. In this mode, the menu appears when you right-click on the status window.
- The setting "Swap left/right clicks in mouse navigation mode" swaps the left and right click actions.

## Function keys

<img src="images/fkeys.svg" width="700" alt="Function keys">

| Key | Action | Default |
| --- | --- | --- |
| F1 | Lock / unlock the fit to the screen (see "Fit to the screen") | — |
| F2 | Rename the file (see "Rename") | — |
| F3 | Mouse navigation mode (see "Mouse navigation mode") | — |
| F4 | Window frame ON / OFF | ON |
| F5 | Reload (SHIFT+F5 restarts NViewer and reloads) | — |
| F8 | See-through display of transparent areas ON / OFF | ON |
| F9 | Fill the backdrop (outside the window) with a single color ON / OFF | OFF |
| F10 | Tree navigation ON / OFF (see "Tree navigation (F10)") | OFF |
| F11 | Show / hide the status window | Hidden |
| F12 | Always on top ON / OFF | OFF |

The ON / OFF states of F4 / F8 / F9 / F10 / F11 / F12 are saved in the settings file (`settings.json`) and carried over to the next start.

## See-through display

F8 switches how transparent and semi-transparent areas in PNG and other images are shown.

| State | Transparent areas | Semi-transparent areas |
| --- | --- | --- |
| ON | See-through | Partly see-through |
| OFF | Shown in the "transparent area color" | Blended with the "transparent area color" |

- The "transparent area color" can be changed with the setting "Transparent area color (when transparency is OFF)".

## Fill the backdrop (outside the window)

F9 fills the backdrop (outside the window) with a single color. (On multiple monitors, only the monitor showing the image is filled.)

- The fill color can be changed with the setting "Backdrop color".
- When the backdrop fill is ON, the setting "Backdrop with multiple instances" selects whether only the active image or all images shown on the same monitor are shown on top of the backdrop.

## Window frame

F4 shows the window frame. The same frame is also shown on the status window while it is shown.

- Even when the setting is OFF, the frame is shown while the right SHIFT is held down.
- The frame color can be selected with the setting "Window frame color".
- The frame position (outside / inside) is selected with the setting "Window frame position".\
"Draw outside the window" (default) draws the frame around the outside of the image. "Draw inside the window" draws it over the edge of the image.

## Always on top

F12 keeps the window on top.

- To send the window behind other windows, use ALT+ESC (while always on top is on with F12, always on top takes priority).

## Reload

| Key | Action |
| --- | --- |
| F5 | Reload the current image (the view state file, if the image is shown from a view state file) |
| SHIFT+F5 | Restart NViewer, then reload in the same way as F5 |

- The image is shown in the same state as when the image or view state file was opened (initial state). A lock made with F1 is kept.
- While a clipboard image is shown, neither F5 nor SHIFT+F5 works.

## Information

### Info panel (right SHIFT)

While the right SHIFT is held down, image information is shown at the lower right of the monitor showing the image. Above the information, a function key guide (what F1–F12 do) is shown. Keys that turn a feature ON / OFF change color while the feature is ON.

| Contents |
| --- |
| State (ON TOP, Height locked / Width locked, Height fit / Width fit, Mouse nav, Tree nav, Frame, See-through, Backdrop: ON / OFF) and memory used |
| File name, folder (for an image in an archive, the archive and the path in the archive), view state file name |
| Size and modified time, position in the folder or archive |
| Image format, pixel size, pixel format, resolution (dpi), number of frames (when one file contains several images, such as an animated GIF) |
| Window position and size, image position and size, zoom and orientation |
| The number of images skipped because of errors during the last operation, and the name of the last skipped file |
| Prefetch state (see "Prefetch") |

- Used is the memory used by this NViewer, and All is the total memory used by all running NViewers (the number in parentheses is the number of instances).
- The window position is in desktop coordinates (the top left of the main monitor is the origin).
- The image position is in coordinates with the top left of the window showing it as the origin.

### Status window (F11)

Shows the same contents as the info panel (except the function key guide) in a separate status window.

- Move it by mouse drag.
- + / - while holding CTRL, or CTRL+mouse wheel, changes the text size.
- Right-click on the status window to show the NViewer menu.
- The setting "Status window with multiple instances" selects whether the status windows of all NViewers are shown side by side or only that of the active NViewer.

### File info (I)

The I key shows information about the image file. Press I again to close it.

| Operation | Description |
| --- | --- |
| Select cells and press CTRL+C | Copy the selected cells |
| "Copy all" button | Copy the whole table |
| F2 / double-click | Select part of a value and copy it |
| + / - while holding CTRL, CTRL+mouse wheel | Text size. CTRL+0 returns it to the original size |
| SHIFT+0 | Return the column widths to the original widths |

## Rename

F2 renames the current file.

- Images in archives cannot be renamed.

## Copy and paste

### Copy (CTRL+C)

Copies the current image to the clipboard. The following is copied.

| What is copied | Description |
| --- | --- |
| Image | In the orientation with rotation and flipping applied. Zoom is not applied (original size). Pasting into Paint or another image program pastes this image. Transparent areas stay transparent or become the "transparent area color", depending on the program pasted into |
| File location | When the image is shown from a file and is in the orientation it had when loaded (not copied when rotated or flipped). Pasting into Explorer copies the file (except for images in archives). Pasting into Notepad or similar pastes the file path |

- When pasted into NViewer, the original file is opened if the file location was copied. If the image was copied while rotated or flipped, the image in that orientation is opened.

### Paste (CTRL+V)

Pastes a copied image (the image on the clipboard) and opens it.

- Images copied from inside a zip opened in Explorer cannot be opened.

### While a clipboard image is shown

- The following operations cannot be used.
  - Viewing the previous and next image files (T1 / T3, etc.)
  - F2 (rename)
  - F5 / SHIFT+F5 (reload)
  - CTRL+T2 (show in Explorer)
  - CTRL+S (save the view state)
- The image can be saved with CTRL+SHIFT+S. After that, it can be handled like an ordinary image file.

## View state files

CTRL+S saves the current view state to a view state file (.nviewer). Opening a saved view state file restores the view at the time it was saved.

- Only the information is saved. The image data itself is not saved.
- If the monitor used at the time of saving is not found and the window would be almost invisible on every screen, the window is shown at the center of the monitor with the mouse cursor.

### Confirmation after renaming

If you rename, with F2, an image shown from a view state file, and then change to another image without saving the view state, a confirmation dialog appears.
When the setting "Strictly check view state file links" is on, the check is also done for files renamed by means other than F2.

## Save image

CTRL+SHIFT+S saves the current image.

| Format | What is saved |
| --- | --- |
| PNG | Rotation and flipping are applied. Zoom is not applied (original size). Transparent areas are kept. |
| JPEG | Rotation and flipping are applied. Zoom is not applied (original size). Transparent areas are saved in the "transparent area color". |
| Original (no re-encoding) | The original file is copied as is. Therefore, rotation and flipping in NViewer are not applied to the saved file. |

## Prefetch

When locked with F1, the previous and next images are loaded ahead. This can make changing to the previous and next images faster.

- The setting "Prefetch" turns prefetch ON / OFF.
- The setting "Prefetch memory limit" selects the upper limit of memory used for prefetch. This amount is the upper limit of the total memory that all running NViewers use for prefetch.
- "Forward:backward ratio" selects the ratio of the number of images prefetched forward (the next direction) and backward (the previous direction).
- When free memory becomes low, prefetch stops. When free memory becomes even lower, the memory used for prefetch is released in order.

The status window and the info panel show the following.

```
Prefetch: forward 12  backward 12
Memory: Used 3,120 MB (all 5,400 MB) / Limit 16,300 MB (50%)  Free 9,840 MB
```

| Item | Meaning |
| --- | --- |
| Used | Memory this NViewer uses for prefetch (in parentheses, the total used by all running NViewers) |
| Limit | Upper limit of the total memory that all running NViewers use for prefetch |
| Free | Free memory of the whole PC |
| * | The reason prefetch has stopped (after Limit: the limit was reached; after Free: not enough free memory) |
| # | Waiting for another NViewer to release memory |

## Multiple instances

Several NViewers can run at the same time.

### Display settings for multiple instances

Set from the right-click menu.

| Item | Choices |
| --- | --- |
| Status window with multiple instances | (When the status window is ON) Show only the active NViewer's (default) / Show all NViewers' (slightly offset) |
| Backdrop with multiple instances | (When the backdrop fill is ON) Bring only the active NViewer's image to the front (default) / Bring all NViewer images on the same monitor to the front |
| Window frame with multiple instances | (When the window frame is ON) Show only on the active NViewer (default) / Show on all NViewers |

- "The active NViewer" means the NViewer that was made active last.

## Right-click menu

| Item | Shortcut | Description | Default |
| --- | --- | --- | --- |
| Open... | CTRL+O | Open dialog | — |
| Paste and open (V) | CTRL+V | Open the contents of the clipboard | — |
| Copy | CTRL+C | Copy the current image | — |
| Save view state... | CTRL+S | Save a view state file | — |
| Save image... | CTRL+SHIFT+S | Save the image | — |
| Rename... | F2 | Rename the file | — |
| File info... | I | File info | — |
| Show in Explorer | CTRL+T2 | Show in Explorer | — |
| Reload | F5 | Reload | — |
| Restart and reload | SHIFT+F5 | Restart and reload | — |
| Lock the fit to the screen width | F1 | Lock / unlock | — |
| Mouse navigation mode | F3 | Mouse navigation mode | — |
| Navigate into subfolders and archives | F10 | See "Tree navigation (F10)" | OFF |
| Always on top | F12 | Always on top | OFF |
| See-through transparent areas | F8 | See-through display | ON |
| Transparent area color (when transparency is OFF)... (#…) | — | Color of transparent areas when the see-through display is OFF. The value in parentheses is the current color | #000000 |
| Status window | F11 | Status window | OFF |
| Status window with multiple instances (N) | — | See "Multiple instances" | Show only the active NViewer's |
| Fill the backdrop (outside the window) | F9 | Fill | OFF |
| Backdrop color... | — | Fill color | #0000C0 |
| Backdrop with multiple instances | — | See "Multiple instances" | Bring only the active NViewer's image to the front |
| Show the window frame (Z) | F4 | Window frame | ON |
| Window frame color (Y)... | — | Window frame color | #FF00FF |
| Window frame position (J) | — | Draw outside the window / Draw inside the window | Outside |
| Window frame with multiple instances (Q) | — | See "Multiple instances" | Show only on the active NViewer |
| Remove the window size limit (normally 10000px) (1) | — | ON sets the limit to 32767 px | OFF |
| SHIFT+↑/↓/←/→ moves across monitors (2) | — | ON lets snapping cross monitors | ON |
| Apply EXIF orientation (3) | — | ON rotates the image to the orientation it was taken in | ON |
| Keep the screen fit with T1/T2/T3 (4) | — | See "Fit to the screen" | ON |
| Return to the screen center when navigating with T1/T3 | — | See "View the previous and next image files" | OFF |
| Swap previous/next on T1 and T3 | — | See "View the previous and next image files" | OFF |
| Swap left/right clicks in mouse navigation mode | — | See "Mouse navigation mode" | OFF |
| View state save folder... | — | Save folder for view state files | not set |
| Prefer the save folder setting (view state) (5) | — | ON opens the save dialog in the save folder | OFF |
| Strictly check view state file links (6) | — | See "View state files" | ON |
| Image save folder (P)... | — | Save folder for images | not set |
| Prefer the save folder setting (image) (7) | — | ON opens the save dialog in the save folder | OFF |
| Prefetch (preload nearby images while locked with F1) (8) | — | See "Prefetch" | ON |
| Prefetch memory limit (n%, about n GB) (9) | — | 0–100% | 50% |
| Forward:backward ratio (n:n) (0) | — | 10:0–0:10 | 5:5 |
| Release memory when another NViewer starts prefetching (H) | — | See "Prefetch" | ON |
| Beep on errors | — | Beep when an error occurs | ON |
| Language | — | Display language | 日本語 (Japanese) |
| About(A)... | — | Version, copyright notice, location of NViewer.exe (click to open the folder) | — |
| Exit NViewer | SHIFT+ESC | Exit | — |

## Display language

Select the display language with the setting "Language".

- The default is Japanese.
- Language files are placed in the `language` folder in the same location as NViewer.exe, named language.<language code>.json. A file for English is included.
- A language can be added by placing a language file in the `language` folder in the same location as NViewer.exe. `language/language.en.json` is made so that an AI can create a language file from it (instructions for translation are written at the beginning of the file). Give the file to an AI and ask it to translate it into your language.
- Text with no matching translation is shown in Japanese.

## Settings file

Settings are saved to `settings.json` in the same folder as NViewer.exe.

- Settings changed from the menu are written to `settings.json` immediately.
- If you edit it directly while NViewer is running, the changes take effect from the next start (or SHIFT+F5).
- Items not written in `settings.json` use the default values.
- If the settings file cannot be read, a warning is shown and NViewer starts with the default values (the settings file is not overwritten).

## Notes

- Keys that include ALT may overlap with operations of Windows or resident tools, depending on the environment.
- In Windows, ALT+SHIFT (Windows 11) or CTRL+SHIFT (Windows 10) may be assigned to switching input languages. In that case, pressing ALT+SHIFT+↑/↓/←/→ and similar keys also switches the input language. This assignment can be turned off in the Windows settings (Settings → Time & language → Typing → Advanced keyboard settings → Input language hot keys).
- No color correction is done using color information embedded in image files (ICC profiles).

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
