# Changelog

All notable releases and updates to **AuraPDF — Neon Edition** are documented in this file.

---

## [v1.0.3] — Neon Edition (Fluid 8K Toolbar, Full Settings Labels & 4-Part Updater — January 1, 2027)

Major UI polish and scaling update shipping native builds for **Windows (`x64` & `x86`)**, **macOS (Apple Silicon `arm64` & Intel `x64`)**, and **Linux (`AppImage` & `.deb`)** — all verified with **19 / 19 automated tests** and strict `<= 90 MB` footprint gates.

### Packages Included
- **`AuraPDF_Setup_1.0.3_x64.exe`** (`16.53 MB`) — Native 64-bit Windows installer (`48.33 MB` installed, recommended).
- **`AuraPDF_Setup_1.0.3_x86.exe`** (`14.97 MB`) — Native 32-bit Windows installer (`43.94 MB` installed).
- **`AuraPDF_1.0.3_macOS_arm64.dmg`** (`15.44 MB`) — Native Apple Silicon (`M1/M2/M3/M4`) macOS bundle.
- **`AuraPDF_1.0.3_macOS_x64.dmg`** (`17.00 MB`) — Native Intel macOS bundle.
- **`AuraPDF_1.0.3_linux_x86_64.AppImage`** (`36.68 MB`) — Portable universal Linux AppImage.
- **`AuraPDF_1.0.3_linux_amd64.deb`** (`3.77 MB`) — Ultra-compact native Debian/Ubuntu package using system Qt 6.

### Highlights
- **Edge-to-Edge Fluid Reader Toolbar (Small Screens → 4K → 8K):** Eliminated empty white gaps between toolbar groups and scaled button sizes, icons, zoom capsule, **Smart Assistant** capsule, and typography smoothly across 6 tiers (`sm`, `md`, `lg`, `xl`, `4k`, `8k`).
- **Full Settings Sidebar Labels (Zero Truncation):** Dynamically sizes the Settings category sidebar from actual localized font metrics (`Qt::ElideNone` + word-wrap fallback) across languages.
- **Top Header Filename & Icon Separation:** Fixed filename overlap against app/PDF icons with fixed-size icons, `max-width: 220px` middle-elision, and full-name hover tooltip.
- **Smart Assistant Sidebar Polish:** Full unclipped header title and balanced vertical spacing displaying all 4 quick-action buttons cleanly at standard laptop/desktop heights (with fallback scroll on very short windows).
- **4-Part Semantic Version Auto-Updater:** Added `build` component comparison (`major.minor.patch.build`) so future updates like `v1.0.3.1` are detected automatically.

---

## [v1.0.2] — Neon Edition (Responsive UI, DPI Scaling & Cross-Platform Update — January 1, 2027)

Stability, responsiveness, and high-DPI scaling update shipping native builds for **Windows (`x64` & `x86`)**, **macOS (Apple Silicon `arm64` & Intel `x64`)**, and **Linux (`AppImage` & `.deb`)** — all verified with **19 / 19 automated tests** and strict `<= 90 MB` footprint gates.

### Packages Included
- **`AuraPDF_Setup_1.0.2_x64.exe`** (`16.53 MB`) — Native 64-bit Windows installer (`48.32 MB` installed, recommended).
- **`AuraPDF_Setup_1.0.2_x86.exe`** (`14.97 MB`) — Native 32-bit Windows installer (`43.92 MB` installed).
- **`AuraPDF_1.0.2_macOS_arm64.dmg`** (`15.43 MB`) — Native Apple Silicon (`M1/M2/M3/M4`) macOS bundle.
- **`AuraPDF_1.0.2_macOS_x64.dmg`** (`16.99 MB`) — Native Intel macOS bundle.
- **`AuraPDF_1.0.2_linux_x86_64.AppImage`** (`36.67 MB`) — Portable universal Linux AppImage.
- **`AuraPDF_1.0.2_linux_amd64.deb`** (`3.77 MB`) — Ultra-compact native Debian/Ubuntu package using system Qt 6.

### Highlights
- **AI Assistant Sidebar (Zero Overlap Guarantee):** Rebuilt the Smart Assistant welcome area with a strict vertical flex layout (`fixed header`, `scrollable middle body`, `pinned footer`) so welcome content and action cards never overlap on short or narrow viewports.
- **Adaptive Layout Across All Resolutions & Split-Screen:** Added a frameless horizontal-scroll reader toolbar with wheel support, responsive `< 1400px` compact and `< 860px` narrow breakpoints, dynamic tab width scaling, flexible sidebar/storage bar sizing, and relaxed minimum bounds (`560×400`) across all 89 languages (RTL Arabic & long LTR strings).
- **Full Windows Per-Monitor V2 DPI Awareness:** Embedded an `asInvoker` manifest (`PerMonitorV2`, UTF-8, long-path aware) with dynamic `WM_DPICHANGED` and `WM_GETMINMAXINFO` work-area handling.
- **Automated Multi-Viewport Verification:** Added `testResponsiveViewportsAndAiSidebarZeroOverlap` verifying `640×720`, `960×540`, `1280×720`, `1366×768`, `1536×864`, and `1920×1080` across Arabic (RTL), English (LTR), and German (LTR) in Light & Dark modes (`19 / 19 PASS` on every platform).

---

## [v1.0.1] — Neon Edition (Cross-Platform Update — December 31, 2026)

Cross-platform expansion and UI polish update in the `1.0` series, now shipping native builds for **Windows (`x64` & `x86`)**, **macOS (Apple Silicon `arm64` & Intel `x64`)**, and **Linux (`AppImage` & `.deb`)** — all verified with **18 / 18 automated tests** and strict `<= 90 MB` footprint discipline.

### Packages Included
- **`AuraPDF_Setup_1.0.1_x64.exe`** (`16.53 MB`) — Native 64-bit Windows installer (`48.30 MB` installed, recommended).
- **`AuraPDF_Setup_1.0.1_x86.exe`** (`14.96 MB`) — Native 32-bit Windows installer (`43.90 MB` installed).
- **`AuraPDF_1.0.1_macOS_arm64.dmg`** (`15.42 MB`) — Native Apple Silicon (`M1/M2/M3/M4`) macOS bundle (`33.88 MB` `.app`).
- **`AuraPDF_1.0.1_macOS_x64.dmg`** (`16.99 MB`) — Native Intel macOS bundle (`36.15 MB` `.app`).
- **`AuraPDF_1.0.1_linux_x86_64.AppImage`** (`36.67 MB`) — Portable universal Linux AppImage (runs on Ubuntu, Fedora, Arch, Mint, etc.).
- **`AuraPDF_1.0.1_linux_amd64.deb`** (`3.76 MB`) — Ultra-compact native Debian/Ubuntu package using system Qt 6.

### New Platform Support & Improvements
- **Native macOS Edition (`arm64` & `x64`):** Drag-to-Applications `.dmg`, Finder `.pdf` double-click handling (`QFileOpenEvent`), native system TLS (`libcurl`), native Apple typography, POSIX crash logging, and built-in `.dmg` auto-updater.
- **Native Linux Edition (`AppImage` & `.deb`):** XDG `.desktop` / `xdg-mime` PDF registration, file-manager reveal via `DBus`, native system TLS (`libcurl`), POSIX crash logging, and built-in AppImage auto-updater.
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
