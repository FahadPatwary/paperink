<div align="center">

# PaperInk

**Read, write on and edit PDFs, and keep notebooks, on Windows.**

A fast, pen-first PDF reader, editor and notebook. It works fully on your own PC: your documents and handwriting are never uploaded by PaperInk.

[**Download the latest version**](https://github.com/FahadPatwary/paperink/releases/latest)

</div>

---

<div align="center">

<img src="docs/images/home.png" alt="PaperInk home screen with your library" width="820">

<img src="docs/images/notebook.png" alt="A notebook page with glitter ink, highlighter and shapes" width="820">

<img src="docs/images/colors.png" alt="Colour, glitter and gradient ink picker" width="260">

</div>

---

## What you can do

### Write and mark up
- **Pens made for handwriting:** pressure-sensitive pens, a highlighter that snaps to text, presets you can switch with a tap, and palm rejection for tablets and stylus laptops.
- **Glitter and gradient ink:** gold, rose, ocean and more, plus a glitter maker for your own. They show live as you write and are kept when you export to PDF.
- **Shapes that draw themselves:** sketch a line, arrow, box, triangle or circle and PaperInk recognises it and redraws it neatly, with a hand-drawn feel.
- **Eraser, lasso, text, whiteout and signatures:** select and move ink, type anywhere on a page, cover text, and sign documents.
- **Clear annotations** on the current page or on every page, with full undo.

### Read and edit PDFs
- Smooth reading with fit-width, fit-page and actual-size views, split view for two documents side by side, and a distraction-free full-screen mode.
- Edit existing PDF text, fill in forms, add, remove, reorder and extract pages, and merge files.
- **Search inside scanned pages:** automatic text recognition (OCR) makes them searchable.
- Open **Word and PowerPoint** files too: they are converted to PDF for you.

### Notebooks and library
- Notebooks on lined, grid, Cornell or music paper with covers.
- **One library:** every document and notebook lives in a single folder you control, with folders, tags, search, earlier versions and a Recently Deleted bin.
- Documents save by themselves, and a recovery copy is kept so a crash or power cut doesn't lose your work.

### Backup and updates
- **One-way backup to OneDrive:** PaperInk keeps a copy of your library in a OneDrive folder. It never writes back into your library, and a status badge shows when everything is safely backed up.
- **Updates inside the app:** PaperInk finds new versions here on GitHub, checks the download against its checksum and installs it over the old one. Your settings and documents stay as they are.

## Install

1. Open the [Releases](https://github.com/FahadPatwary/paperink/releases) page and download **PaperInk-Setup** (installer) or **PaperInk-…-portable.exe** (no install).
2. Run it. The installer adds a Start menu entry and, if you choose, "Open with" for PDF, Word and PowerPoint files. It installs for your user, with no administrator rights needed.
3. PaperInk needs the free [.NET 10 Desktop Runtime](https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe). The installer downloads it for you if it is missing.

Windows may show an "unknown publisher" warning, because the installer isn't code-signed yet. Choose **More info**, then **Run anyway**.

**Requirements:** Windows 10 or 11, 64-bit.

## Privacy

PaperInk never uploads your documents or handwriting itself. Files stay in your library folder on your PC. If you turn on the OneDrive backup, OneDrive does the uploading, to your own account. The only network request PaperInk makes by itself is the check for a newer version on GitHub, which you can turn off in **Settings → About**.

## About

Made by **Fahad Patwary**, a software engineer in Dhaka, Bangladesh. [fahadpatwary.com](https://fahadpatwary.com)

PaperInk is built with WPF (ink), PDFium (rendering), PdfPig (text analysis) and PDFsharp (writing PDFs).

## License

Copyright (c) 2026 Fahad Patwary. **All Rights Reserved.** See [LICENSE](LICENSE).
