<div align="center">

<img src="docs/images/icon.png" width="96" alt="PaperInk logo">

# PaperInk

**Read, write on and edit PDFs on Windows. Handwrite like on paper, change the PDF's own text, and keep it all in one tidy library.**

PaperInk works fully on your own PC: your documents and handwriting are never uploaded by PaperInk.

[![Latest release](https://img.shields.io/github/v/release/FahadPatwary/paperink?label=release&color=4F46E5)](https://github.com/FahadPatwary/paperink/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)
![Works offline](https://img.shields.io/badge/works-offline-16A34A)

[**Download**](https://github.com/FahadPatwary/paperink/releases/latest) · [What's new](#whats-new-in-124) · [Features](#features) · [Shortcuts](#keyboard-shortcuts)

<img src="docs/images/find-replace.jpg" alt="PaperInk with a lecture PDF open, the Find & Replace bar replacing Professor Lee with Dr. Rivera" width="900">

</div>

## Download

| | File | |
|---|---|---|
| **Installer** (recommended) | `PaperInk-Setup-<version>.exe` | Installs for you without an admin prompt (or for all users). Adds a Start menu entry, an optional desktop shortcut and *Open with* for PDF, Word and PowerPoint. |
| **Portable** | `PaperInk-<version>-portable.exe` | One file, nothing installed. Run it from the desktop or a USB stick. |

Both are on the [Releases page](https://github.com/FahadPatwary/paperink/releases/latest). PaperInk needs the
[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (the installer downloads and installs it for you if it's missing).
PaperInk checks for updates by itself and offers each new version once. You can also check from **Settings > About > Check now**.

> The installer isn't code-signed yet, so Windows SmartScreen may say "Unknown publisher". Choose **More info > Run anyway**.

## What's new in 1.2.4

- **PaperInk is a product of Alekkho.** The Made by card in Settings › About now ends with the Alekkho logo, linking to [alekkho.com](https://alekkho.com/).

Also new since 1.2.0 (in 1.2.2):

- **Shapes bar.** Pick a shape at the bottom of the window and drag it onto the page: lines, arrows, boxes, circles, stars, speech bubbles, ticks, crosses and numbered badges. The **style** button sets hand-drawn or clean lines, dashes and fill. Alt-drag makes a copy.
- **Find anything with Ctrl+K.** Type what you want ("rotate", "lined paper", "go to 12", "dark") and press Enter. It covers every command, your open tabs and your recent files.
- **Document icons.** Every tab and library card shows what it is (PDF, notebook, Word or PowerPoint), and you can give any document its own picture and colour.
- **A more polished look.** A soft Windows 11 tint behind the title bar, a pen tray with live samples, an optional pointer that shows the pen at its real size and colour, and smoother menus.

[Download the latest version →](https://github.com/FahadPatwary/paperink/releases/latest)

## Features

<table>
<tr>
<td width="50%"><img src="docs/images/notebook.jpg" alt="A lined notebook page with handwriting, a highlight, shapes and gradient ink"></td>
<td width="50%"><img src="docs/images/home.jpg" alt="The home screen with notebook covers and the library"></td>
</tr>
<tr>
<td><b>Write like on paper.</b> Pressure-sensitive pens, highlighters, shapes and glitter or gradient ink.</td>
<td><b>One library.</b> Notebooks with covers, PDFs, folders and tags, all on the home screen.</td>
</tr>
<tr>
<td><img src="docs/images/contents.jpg" alt="The Contents tab showing the PDF's outline next to the page"></td>
<td><img src="docs/images/print.jpg" alt="PaperInk's print window with a page preview and options"></td>
</tr>
<tr>
<td><b>Contents and bookmarks.</b> Jump through chapters and add your own bookmarks.</td>
<td><b>Print what you see.</b> Includes your ink, with a preview of each sheet.</td>
</tr>
</table>

### ✍️ Write and draw
- **Six pen types:** fountain, ballpoint, pencil, brush, marker and calligraphy. Each one remembers its colour, size and feel: opacity, stabilization, pressure, tapered ends and nib shape.
- **Highlighter that snaps to text.** Swipe over printed words and the highlight lines up neatly, line by line.
- **Shapes.** Place them from the shapes bar (press **S**), or draw a rough box, circle or arrow and it straightens. The **lasso** moves, resizes, recolours, copies and pastes anything.
- **Favorite pens:** one-click presets, picked with keys **1–9**.
- **Pen only and palm rejection.** The pen writes while fingers scroll and zoom, and a resting hand is ignored.
- **Turn the page** like real paper while you write (Alt + scroll). Works with **Wacom, XP-Pen, Huion and Surface** pens, including pressure and the eraser end.

### 📝 Edit PDFs
- **Edit the PDF's own text** (press **X**). Click any text, including rotated text, scanned pages and text in pictures (OCR). Your words are written back in the **PDF's own font**, so any PDF viewer shows the change. [How it works ↓](#how-pdf-text-editing-works)
- **Find & Replace** across the whole document: match case, whole word, regular expressions (`$1`), and a page limit. **Replace all** shows its progress and can be cancelled, and one Ctrl+Z undoes it. Your text boxes, form answers and OCR'd scans are included.
- **Add** text, whiteout, images and signatures. Images go exactly where you click.
- **Fill forms and sign.** Fill in fields with Tab between them. Draw, type or import a signature; an imported one can be cropped and cleaned up.
- **Pages:** reorder, rotate, duplicate, delete, insert another PDF, or **extract pages** (`1-3, 5, 8-end`) to a new file.
- **Word and PowerPoint** files open like PDFs (converted with Microsoft Office or LibreOffice). The original file is never changed.

### 📚 Read and organize
- **Tabs and split view.** Open several documents, or two side by side (Ctrl+\\), for example the exam on the left and your notes on the right.
- **Search** across all pages, including scanned ones, with **Contents**, bookmarks and a page box in the status bar: **‹ Page [ 12 ] of 257 ›**.
- **Notebooks** with lined, grid, dotted, Cornell, engineering and music paper, in any colour, with 50 designed **covers** or your own photo.
- **The library** keeps everything in one folder (`Documents\PaperInk`), with folders, **tags**, **previous versions** and **Recently deleted**.
- **Autosave and recovery.** Notebooks save themselves, and unsaved PDFs are backed up every 45 seconds and offered back after a crash.
- **OneDrive backup** (optional). It never overwrites another device's changes.
- **Fast with big files.** A 4,420-page book opens in about a second and scrolls smoothly.

### 🎨 Made for Windows 11
- Light and dark mode, accent colours, and interface sizes from 90% to 150%.
- Questions appear as cards with buttons that say what they do. Anything destructive is red and can be undone.

<p align="center">
<img src="docs/images/dark.jpg" alt="PaperInk in dark mode" width="640">
<img src="docs/images/clear.png" alt="The Clear annotations card with a page / all pages switch and a count of marks by kind" width="320">
</p>

When you save, your ink and text are written into the PDF itself, so every PDF viewer shows them. Reopen the
file in PaperInk and everything you added can still be edited.

## Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| P | Pen | Ctrl+Z / Ctrl+Y | Undo / redo |
| H | Highlighter | Ctrl+C / X / V | Copy / cut / paste |
| E | Eraser | Del | Delete selection |
| V | Lasso | Ctrl+S | Save (Ctrl+Shift+S: Save as) |
| S | Shapes | Ctrl+O / Ctrl+N | Open / new notebook |
| T | Add text | Ctrl+Tab, Ctrl+W | Next tab, close tab |
| X | Edit PDF text | Ctrl + / Ctrl − / Ctrl+0 | Zoom |
| W | Whiteout | Hold Space | Pan around |
| Ctrl+F | Find | F3 / Shift+F3 | Next / previous match |
| Ctrl+H | Find and replace | Ctrl+Enter (in Replace with) | Replace all |
| Ctrl+G | Go to page | Home / End | First / last page |
| Ctrl+E | Extract pages | Ctrl+P | Print |
| Ctrl+D | Bookmark this page | F2 / Del (in Contents) | Rename / delete a bookmark |
| Ctrl+\\ | Split view | Alt + scroll | Turn the page |
| Ctrl+K | Find any command | F1 | All shortcuts |
| F11 | Full screen | | |

Tip: hold **Shift** while dropping a PDF to insert its pages into the current document instead of opening a new tab.

## Pen tablets

PaperInk uses Windows Ink, so Wacom, XP-Pen, Huion and Surface pens work with pressure and the eraser end.

- **Settings > Pen & writing** adjusts smoothing, pressure feel and palm rejection timing.
- **Wacom:** in *Wacom Tablet Properties > Mapping*, keep **Use Windows Ink** on.
- *Use modern pen input* (on by default) works best with Wacom drivers. If your pen misbehaves, turn it off and restart PaperInk.

## How PDF text editing works

1. Click outlined text. PaperInk takes exactly those characters out of the page, and a text box appears in their place.
2. Click away or press **Esc**. Your text is written back with the **PDF's own embedded font**, size, colour and spacing.
   The PDF engine then redraws the page, so what you see is what's in the file.

A **solid** outline means the text is rewritten in its own font. A **dashed** outline means it will be covered and
re-typed in the closest installed font. That happens when:

- **A letter isn't in the embedded font.** PDFs usually embed only the letters they use.
- **The PDF draws its text as shapes.** Many design-tool exports do this.
- **The text is only pixels**, such as scans or screenshots. Windows OCR reads it first.

<details>
<summary><b>What gets found, and how it's edited</b></summary>

| Text on the page | Found by | Edited as |
|---|---|---|
| Normal PDF text (any font, kerning, spacing, scaling, Type3, nested objects) | PdfPig, with PaperInk's own word and line grouping | Same font |
| Rotated text and pages with /Rotate 90, 180 or 270 | same | Same font |
| Text drawn twice for a bold effect | same (duplicates merged) | Same font; both copies replaced |
| Scanned pages with a hidden OCR layer | the hidden layer | Similar font; the image text is covered and the hidden letters replaced |
| Text only in pixels | Windows OCR (automatic on pages with no text) | Similar font |
| Anything the parser can't read | PDFium as a safety net | Similar font |

For similar-font edits, the background colour is sampled around the text, the cover is stretched over the visible
letters, and the weight is read from the stroke thickness. When text had to be covered rather than removed, the old
letters stay in the file under the cover: they're invisible, but other apps can still find or copy them. OCR uses the
languages installed in Windows.

</details>

Made by [Alekkho](https://alekkho.com/)

## License

Copyright © 2026 Fahad Patwary. All rights reserved. See [LICENSE](LICENSE).
