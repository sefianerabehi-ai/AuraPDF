# Changelog

All notable releases and updates to **AuraPDF — Neon Edition** are documented in this file.

---

## [v1.0.1] — Neon Edition (Patch Update — December 31, 2026)

Focused UI polish update in the `1.0` series for both **Windows 64-bit (`x64`)** and **Windows 32-bit (`x86`)**, also enabling live verification of the built-in **GitHub Releases Auto-Updater** directly from `v1.0`.

### Installers Included
- **`AuraPDF_Setup_1.0.1_x64.exe`** — Native 64-bit installer for Windows 10 / 11 (`x64`, recommended).
- **`AuraPDF_Setup_1.0.1_x86.exe`** — Native 32-bit installer for 32-bit Windows systems (`x86`).

### Improvements & UI Polish
- **Clean Direct Numeric Input for Max Recent Files:** Replaced the spinbox control in **Settings → Storage & Cache** (`Max Recent Files`) with a clean numeric input field (`1–100`) without blank up/down arrow boxes, so users can simply type their preferred limit and click **Save Settings**.
- **Consistent Spinbox Cleanup in Local PDF Tools:** Removed blank spinbox arrow boxes from numeric inputs in the PDF Tools dialog (DPI, watermark angle, and opacity) for crisp Light & Dark theme styling.
- **Auto-Updater In-Place Verification:** Verified seamless `v1.0 → v1.0.1` detection, in-app installer download, and clean in-place upgrade over existing `v1.0` installations while preserving all user preferences, themes, and recent documents.

---

## [v1.0] — Neon Edition (Initial Public Release — December 30, 2026)

Official public desktop release of **AuraPDF** for Windows, shipping native installers for both **Windows 64-bit (`x64`)** and **Windows 32-bit (`x86`)**.

### Installers Included
- **`AuraPDF_Setup_1.0_x64.exe`** — Native 64-bit installer for Windows 10 / 11 (`x64`, recommended).
- **`AuraPDF_Setup_1.0_x86.exe`** — Native 32-bit installer for 32-bit Windows systems (`x86`).

### Core Reading & Navigation
- Native C++ vector PDF rendering engine with crisp HiDPI scaling and maximized startup.
- Smooth continuous vertical scrolling with eased scroll physics and virtualized lazy page rendering.
- Full keyboard navigation (`Up`/`Down`/`Left`/`Right`, `Page Up`/`Page Down`, `Space`/`Shift+Space`, `Home`/`End`, `Ctrl++`, `Ctrl+-`, `Ctrl+0`).
- Modern multi-tab document strip with circular close (`x`) buttons, drag-to-reorder, middle-click close, and a `+` new-tab button.
- Collapsible thumbnails sidebar (`F9` / `Ctrl+B`), Table of Contents / Outline view, and single-page / two-page facing modes.
- Modern Home Hub with direct click-to-open Recent Documents cards, reveal-in-Explorer shortcut, and per-item remove buttons.

### Text Selection, Multilingual Search & Editing
- Native direct PDF text selection (`I-Beam` cursor, double-click word, triple-click line, `Ctrl+A`, `Ctrl+C`) with Unicode NFKC normalization for clean Arabic, English, and French clipboard copy.
- Multilingual full-document search with on-page yellow/orange highlights, `Prev`/`Next` (`F3`/`Shift+F3`) navigation, unclipped match counter, and clean one-click / `Esc` highlight clearing.
- Complete annotation suite: Highlight, Underline, Freehand Pen, Text Boxes, Handwritten Signatures, Form Filling, Watermarks, and Region/Full-Page Snapshots.
- Freely draggable Sticky Notes (intra-page and cross-page) with zoom-independent PDF coordinates, rich theme-aware right-click context menus, directional note placement, color presets, Markdown cleanup, and full Undo/Redo support.
- Floating Active Tool Bar with clean tool exit (`Finish Tool`, `Esc`, toolbar toggle, and right-click exit) preserving 100% of committed edits.
- Local offline PDF tools: Merge, Split, Compress, Convert PDF to/from Images, Organize/Rotate/Delete Pages, and Password Protect/Decrypt.

### Personalization, AI, Printing & Platform Integration
- Independent **Appearance Mode** (**Light**, **Dark**, **Auto / System**) paired live with **7 Color Themes** (*Neon Violet*, *Ocean Blue*, *Emerald Green*, *Royal Aurora*, *Warm Amber*, *Crimson Rose*, *Graphite Slate*) with instant zero-restart switching.
- Full localization across **89 languages** with native automatic **RTL/LTR** layout mirroring.
- Live-preview **Print Studio** with printer selection, custom page ranges, portrait/landscape orientation, paper size picker, copies control, and zoomable preview.
- Optional **Smart Assistant (Gemini AI)** sidebar for on-demand document summaries, topic explanations, translation, and equation/exercise assistance.
- Native Windows Share menu (Windows Share UI, `CF_HDROP` direct file copy for WhatsApp/Telegram, Email attachment, and Copy Path).
- Strict **`<= 90 MB`** total footprint discipline with real-time status bar usage monitor and one-click cache cleanup.
- Automatic Windows `.pdf` Registered Application / Default PDF Viewer setup.
- Built-in **GitHub Releases Auto-Updater** with non-blocking startup checks, in-app release notes & download progress dialog, and seamless in-place upgrade support.
