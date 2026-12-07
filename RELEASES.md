# NViewer Release notes

English | [日本語](RELEASES.ja.md)

**Updated:** December 7, 2026\
**Author:** UG.

## 0.21 (pre-release) — 2026-12-07

### Fixes

- Fixed the Open dialog freezing when the file type drop-down list was opened

### Additions

- Tree navigation (F10): T1 / T3 also go through the images in subfolders and archives
- The info panel (right SHIFT) shows a function key guide (features that are ON are shown in orange)

## 0.20 (pre-release) — 2026-12-02

First public release.

While the version is 0.x, the formats of the settings file and view state files may change.

### Main features

- Shows images in a window without a frame. The window and the image inside it can be moved and zoomed separately
- Steps through the images in a folder or an archive (zip / rar / 7z)
- Fit to the screen height or width, and lock that state (F1). While locked, the previous and next images are prefetched
- Saving the view to a view state file (.nviewer) and restoring it
- See-through display of transparent and semi-transparent areas (F8), backdrop (outside the window) fill (F9), window frame (F4), always on top (F12)
- Multiple instances
- Display language: Japanese, English. Language files can be added

See the [README](README.md) and the [Manual](docs/manual.md) for all features.

### Requirements

- Windows 10 / 11 (64-bit)
- .NET 10 Desktop Runtime is required

### Limitations

- For animated GIF / WebP, only the first frame is shown
- Password-protected archives and incomplete multi-part archives are not supported
- No color correction is done using color information embedded in image files (ICC profiles)

---

<footer>
<p align="center">Copyright (c) 2026 UG.</p>
</footer>
