> 📦 Archived Dec 2, 2026: This app was originally meant to bring that app's feature to Linux and introducing more features for free, but as of now this project adds almost nothing as the upstream moved on. Flatpak and Microsoft Store are still downloadable.
> > From June 2026, the framework this project's upstream used, ImageGlass, started to support Linux in its v10 release.
> >
> > From August 2026, the upstream app itself started supporting Linux as well, and editing EXIF tags becomes a part of free version feature at least no later than that.


# DragExif

**English | [中文](readmes/README_zh.md)**

- A standalone EXIF metadata viewer and __Editor__.

## About

- DragExif is a cross-platform Flutter desktop application for viewing and editing EXIF metadata from image files. It is based on the GPLv3 part of [ExifGlass](https://github.com/d2phap/ExifGlass) by Dương Diệu Pháp, originally written in C# with Avalonia UI. On top of the original project's viewing function, this app also added drag-to-edit support.

## Download and Installation
[![Get it from Microsoft](https://get.microsoft.com/images/en-us%20dark.svg)](https://apps.microsoft.com/detail/9pntjm05st7q?launch=true&cid=github_readme&mode=full)

### Windows
- You can install the app for from **[Microsoft Store](https://apps.microsoft.com/detail/9pntjm05st7q?launch=true&cid=github_readme&mode=full) for free**, or downloaded it directly from the **[Release Page](https://github.com/AIPBS/drag-exif/releases/)**.

### Linux
- You can install the app from the **[Release Page](https://github.com/AIPBS/drag-exif/releases/)**.
- If you prefer to receive updates, you can use Flatpak.

  > ```sh
  > flatpak --user remote-add --if-not-exists dragexif https://aipbs.github.io/drag-exif/dragexif.flatpakrepo
  > flatpak --user install dragexif com.aipeac.dragexif
  > ```
  > Notice: This is a project-maintained Flatpak remote held on github page, not Flathub.
  > Its packaging and signing workflow are open sourced in this repository.

## Features

- View EXIF, IPTC, XMP, and GPS metadata
- Drag and drop files to load
- Multi-select file list (Ctrl / Shift click)
- Inline editing of tag values
- Add new tags from a searchable catalog
- Undo / Redo support (Ctrl+Z)
- Save changes to files (Ctrl+S)
- Export metadata to Text, CSV, or JSON
- Copy metadata to clipboard
- Image preview panel

## Language

- The application supports **English** and **Chinese (中文)**. Switch languages in **Settings → Language**, or let it follow your system default.

## License

- This project is licensed under the GNU General Public License v3.0 (GPLv3). See the [LICENSE](LICENSE) file for details.
