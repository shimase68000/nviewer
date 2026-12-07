# NViewer Quick guide

English | [日本語](quickstart.ja.md)

For: NViewer version 0.21

See the [README](../README.md) for download and start, and the [Manual (detailed)](manual.md) for all operations.

The display language is Japanese by default. To switch to English, right-click and select Language → English.

## How keys are written in this document

- Keys pressed together are joined with + (example: ALT+SHIFT+↑).
- T1–T9 are the numpad keys 1–9. Turn NumLock on for numpad operations.
- "/" means press one of them (example: T1 / T3).

## Open an image

At start, a gray initial screen appears. Open an image in one of these ways.

| Operation | Description |
| --- | --- |
| Drop | Drop a file or folder on the window |
| CTRL+O / T2 | Open dialog |
| CTRL+V | Paste a copied file or image and open it |
| "Open with" | Open in NViewer from Explorer |

- When a folder or an archive (zip / rar / 7z) is opened, the first image in it is shown.
- Images are shown at original size (100%). If an image does not fit on the screen, it is reduced.

## View the previous and next image files

<img src="images/numpad.svg" width="420" alt="Numpad keys">

| Key | Action |
| --- | --- |
| T1 / T3 | Go to the previous image / next image |
| SHIFT+T1/T3 | Go back / forward 10 images |
| PAGEUP / PAGEDOWN | Go back / forward 20 images |
| SHIFT+PAGEUP/PAGEDOWN | Go back / forward 50 images |
| HOME / END | Go to the first image / last image |

- For an image in a folder, the images in the same folder are used. For an image in an archive, the images in the same archive are used.
- The order is the same as file name order (ascending) in Explorer.
- The new image is shown at the center of the window before the change. When the setting "Return to the screen center when navigating with T1/T3" is on, it is shown at the center of the screen.
- When tree navigation is turned on with F10, T1 / T3 also go through the images in subfolders and archives (see "Tree navigation (F10)" in the [Manual](manual.md)).

## Rotate and flip

| Key | Action |
| --- | --- |
| T7 / T9 | Rotate 90° left / right |
| T8 | Flip vertically |
| T4 / T6 | Flip horizontally |
| T5 | Return to the original orientation |

## Move the window and the image

The window and the image inside it can be moved separately.

| Operation | Description |
| --- | --- |
| Mouse drag | Move the window (it can also be placed off the screen) |
| ↑/↓/←/→ | Move the window in 10 px steps |
| SHIFT+↑/↓/←/→ | Snap the window to the screen edge |
| Drag the window frame | Resize the window |
| SPACE+mouse drag | Move the image inside the window |
| SPACE+↑/↓/←/→ | Move the image inside the window in 10 px steps |
| + / - | Zoom in / out (5% steps) |
| + / - while holding SPACE | Zoom the image inside the window in / out |
| CTRL+0 | Return to original size (100%) |
| SHIFT+0 | Fit the window to the image |
| SPACE+ALT+SHIFT+↑/↓ | Fit the image height to the window |
| SPACE+ALT+SHIFT+←/→ | Fit the image width to the window |
| ALT+0 | Return to the initial state (state, position and orientation when the image was opened) |

## Fit to the screen

| Key | Action |
| --- | --- |
| ALT+SHIFT+↑/↓ | Fit the height to the screen |
| ALT+SHIFT+←/→ | Fit the width to the screen |
| F1 | Lock / unlock the fit made above |
| F3 | Mouse navigation mode (only while locked with F1). Left click shows the next image, right click the previous image (left and right can be swapped in the settings). Press F3 or F1 again to end it |

- After fitting to the screen with ALT+SHIFT+↑/↓/←/→, images opened with T1 / T2 / T3 are also fitted to the screen in the same way. An operation that cannot keep the fit cancels it.
- When locked with F1, the same fit is used when images are changed or other operations are done. Operations that cannot keep the locked fit are restricted.

## Save and restore the view state

- CTRL+S saves the view state to a view state file (.nviewer).
- Opening a saved view state file restores the view at the time it was saved.
- Only the information is saved. The image data itself is not saved.

## Function keys

<img src="images/fkeys.svg" width="700" alt="Function keys">

| Key | Action |
| --- | --- |
| F1 | Lock / unlock the fit to the screen (see "Fit to the screen") |
| F2 | Rename the file |
| F3 | Mouse navigation mode (see "Fit to the screen") |
| F4 | Window frame ON / OFF |
| F5 | Reload |
| F8 | See-through display of transparent areas ON / OFF |
| F9 | Fill the backdrop (outside the window) with a single color ON / OFF |
| F10 | Tree navigation ON / OFF (see "View the previous and next image files") |
| F11 | Show / hide the status window |
| F12 | Always on top ON / OFF |

## File operations

| Key | Action |
| --- | --- |
| CTRL+C | Copy the current image |
| CTRL+SHIFT+S | Save the image (PNG, JPEG, original file as is) |
| I | File info |
| Right SHIFT (while held down) | Show image information and the function key guide |
| CTRL+T2 | Show in Explorer |

## Right-click menu

Right-click to open the menu. Settings are also changed from the menu.

## Minimize and exit

| Key | Action |
| --- | --- |
| ALT+SPACE → N | Minimize (N after ALT+SPACE) |
| SHIFT+ESC | Exit |

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
