<div align="center">

<img src="assets/logo.png" alt="AuraPDF Logo" width="110" />

# AuraPDF — Neon Edition

**A blazing-fast, modern C++ desktop PDF reader & editor for Windows, macOS & Linux with fluid continuous scrolling, rich customization, built-in auto-updates, and Smart Assistant (Gemini AI).**

<p>
  <a href="https://aurapdf-three.vercel.app/">
    <img src="https://img.shields.io/badge/Official%20Website-Live-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website" />
  </a>
  <a href="https://github.com/sefianerabehi-ai/AuraPDF/releases/latest">
    <img src="https://img.shields.io/badge/Version-v1.0.3-6D28D9?style=for-the-badge" alt="Version v1.0.3" />
  </a>
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-0284C7?style=for-the-badge" alt="Windows | macOS | Linux" />
  <img src="https://img.shields.io/badge/Engine-Native%20C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="Native C++" />
  <img src="https://img.shields.io/badge/Total%20Footprint-%E2%89%A4%2090%20MB-059669?style=for-the-badge" alt="Total Footprint <= 90 MB" />
  <img src="https://img.shields.io/badge/Languages-89%20(52%20KB)-7C3AED?style=for-the-badge" alt="89 Languages in 52 KB" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Proprietary%20Freeware-334155?style=for-the-badge" alt="Proprietary Freeware License" />
  </a>
</p>

<br />

<p>
  <a href="https://github.com/sefianerabehi-ai/AuraPDF/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20AuraPDF%20v1.0.3%20(Windows%20%7C%20macOS%20%7C%20Linux)-4F46E5?style=for-the-badge" alt="Download AuraPDF v1.0.3 (Windows | macOS | Linux)" height="44" />
  </a>
</p>

<p>
  <a href="https://aurapdf-three.vercel.app/"><strong>🌐 Visit Official Website</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_Setup_1.0.3_x64.exe"><strong>Windows (64-bit)</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_1.0.3_macOS_arm64.dmg"><strong>macOS (Apple Silicon)</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_1.0.3_linux_x86_64.AppImage"><strong>Linux (AppImage)</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;&bull;&nbsp;
  <a href="https://github.com/sefianerabehi-ai/AuraPDF/issues">Report an Issue</a>
</p>

<br />

<img src="assets/comparison-banner.png" alt="Why AuraPDF is the Best Choice — Comparison between AuraPDF, Adobe Reader, and Foxit Reader" width="100%" />

</div>

---

## Why AuraPDF Outperforms Traditional PDF Readers (Measured Proof & Engineering Benchmarks)

Most desktop PDF readers suffer from bloated installers, hundreds of megabytes of background services, and paywalls locking basic annotation, editing, or AI tools behind expensive monthly subscriptions. **AuraPDF — Neon Edition** was engineered from the ground up in **native C++** to deliver speed, clarity, and complete productivity with verifiable discipline:

### Side-by-Side Technical Comparison

| Metric / Capability | **AuraPDF v1.0.3 (Neon Edition)** | **Adobe Acrobat Reader** | **Foxit PDF Reader** |
| :--- | :---: | :---: | :---: |
| **Windows Installer Size** | **16.53 MB (`x64`) / 14.97 MB (`x86`)** *(~21× smaller than Adobe)* | ~350 MB | ~160 MB |
| **Total Installed Footprint** | **48.33 MB (`x64`) / 43.94 MB (`x86`)** *(strict `<= 90 MB` cap with cache)* | ~750 MB – 1.2 GB+ | ~350 – 550 MB |
| **Live Memory & Cache Cap** | **Enforced `<= 90 MB` total budget** with real-time gauge & 1-click purge | Heavy (high RAM & background services) | Moderate |
| **Core Architecture** | **100% Native C++ + PDFium + WinHTTP** *(zero Electron / zero OpenSSL bloat)* | Heavy legacy plugin stack | Heavy desktop suite |
| **89 Interface Languages** | **All 89 bundled in `52.3 KB` (`.apkg`)** with instant RTL/LTR switch | Separate heavy language packs | Partial / external packs |
| **PDF Editing, Notes & Tools** | **100% Free** *(Annotations, Draggable Notes, Signatures, Forms, Merge/Split/Compress)* | Paid Subscription (`Acrobat Pro`) | Paid Subscription (`Foxit Editor`) |
| **Built-in AI Assistant** | **Included (Gemini AI — Bring Your Own Key, $0 app subscription)** | Paid Add-On (`AI Assistant`) | Paid Subscription |
| **Themes & Dark Mode** | **Independent Light / Dark / System + 7 Live Color Themes** *(zero restart)* | Limited (Light / Dark gray) | Limited skins |
| **Privacy & Local Processing** | **100% Local Offline Processing** *(zero forced cloud uploads)* | Cloud-centric prompts & telemetry | Cloud-integrated prompts |
| **Background Bloatware** | **Zero** *(no always-on background updater daemon)* | Multiple persistent Windows services | Background updater services |

### Verifiable Engineering Proofs (Measured on Release `v1.0.3`)

1. **~21× Smaller Installer & Strict `<= 90 MB` Budget Gate:**
   - Every AuraPDF release build passes an automated packaging footprint gate enforcing a static install size under **55 MB** so that `Installed App + 89 Languages + Max Cache/Temp (35 MB)` can **never exceed 90 MB**.
   - Verified `v1.0.3` static install sizes: **`48.33 MB`** (`x64`) and **`43.94 MB`** (`x86`).
   - Verified `v1.0.3` compressed LZMA2 installers: **`16.53 MB`** (`AuraPDF_Setup_1.0.3_x64.exe`) and **`14.97 MB`** (`AuraPDF_Setup_1.0.3_x86.exe`).
2. **89 Languages Packed into Just `52.3 KB` (`0.05 MB`):**
   - Instead of shipping tens of megabytes of uncompressed translation files, AuraPDF compiles all **89 languages** (including full Arabic/Hebrew/Persian RTL layout mirroring) into a single ultra-compact binary package (`aurapdf_i18n.apkg` = **`52,300 bytes`**) that switches languages live without restarting.
3. **Zero Third-Party Network Bloat (`0 MB` TLS Overhead):**
   - Both the built-in **GitHub Releases Auto-Updater** and optional **Smart Assistant (Gemini AI)** run directly on Windows' native **WinHTTP + Schannel TLS 1.2/1.3** stack—requiring **zero OpenSSL DLLs** and **zero Chromium/Electron runtimes**.
4. **Virtualized Continuous Rendering + Automated Quality Verification:**
   - Pages render lazily on demand (visible viewport + 2-page buffer) with automatic far-page bitmap eviction so even multi-chapter PDFs scroll smoothly without runaway RAM growth.
   - Every `v1.0.3` release binary passed **`19 / 19` automated unit & UI verification tests** on **both** `x64` (`GCC 15.1.0`) and `x86` (`GCC 8.1.0`) plus isolated zero-dependency smoke tests with `0 bytes` crash-log growth.

---

## Visual Showcase

<div align="center">
  <img src="assets/screenshots/smart-assistant.png" alt="AuraPDF Neon Edition — PDF Reader with Smart Assistant AI Panel" width="100%" />
  <br />
  <sub><strong>Full Reader Workspace with Smart Assistant (Gemini AI)</strong></sub>
</div>

<br />

### Light & Dark Reading Experience

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/reader-light.png" alt="AuraPDF Reader — Light Mode" width="100%" /><br />
      <sub><strong>PDF Reader — Light Mode</strong></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/reader-dark.png" alt="AuraPDF Reader — Dark Mode" width="100%" /><br />
      <sub><strong>PDF Reader — Dark Mode</strong></sub>
    </td>
  </tr>
</table>

### Modern Home & Multi-Theme Customization

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/home-light.png" alt="AuraPDF Home — Neon Violet Light Mode" width="100%" /><br />
      <sub><strong>Home Screen — Neon Violet (Light)</strong></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/home-dark.png" alt="AuraPDF Home — Neon Violet Dark Mode" width="100%" /><br />
      <sub><strong>Home Screen — Neon Violet (Dark)</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/theme-emerald.png" alt="AuraPDF Home — Emerald Green Theme" width="100%" /><br />
      <sub><strong>Emerald Green Theme</strong></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/theme-aurora.png" alt="AuraPDF Home — Royal Aurora Theme" width="100%" /><br />
      <sub><strong>Royal Aurora Theme</strong></sub>
    </td>
  </tr>
</table>

### Print Studio & Smart Assistant

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/print-studio.png" alt="AuraPDF Print Studio & Live Page Preview" width="100%" /><br />
      <sub><strong>Print Studio &amp; Live Page Preview</strong></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/smart-assistant.png" alt="AuraPDF Smart Assistant Powered by Gemini AI" width="100%" /><br />
      <sub><strong>Smart Assistant (Gemini AI)</strong></sub>
    </td>
  </tr>
</table>

---

## Download Options (Windows, macOS & Linux)

Choose the native package for your operating system:

| Platform | Recommended For | Package File | Size | SHA-256 (Prefix) | Download |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Windows 64-bit (`x64`)** *(Recommended)* | Modern 64-bit Windows PCs | `AuraPDF_Setup_1.0.3_x64.exe` | **16.53 MB** | `8FBF2B8E...FD058A52E` | [⬇️ Download](https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_Setup_1.0.3_x64.exe) |
| **Windows 32-bit (`x86`)** | 32-bit Windows PCs | `AuraPDF_Setup_1.0.3_x86.exe` | **14.97 MB** | `9DCD0F37...087A846147` | [⬇️ Download](https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_Setup_1.0.3_x86.exe) |
| **macOS Apple Silicon (`arm64`)** | Mac with Apple M1 / M2 / M3 / M4 chip | `AuraPDF_1.0.3_macOS_arm64.dmg` | **15.44 MB** | `438241D1...AF80F9969` | [⬇️ Download](https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_1.0.3_macOS_arm64.dmg) |
| **macOS Intel (`x64`)** | Intel-based Mac | `AuraPDF_1.0.3_macOS_x64.dmg` | **17.00 MB** | `E50E515C...A0EAF0A571ADD` | [⬇️ Download](https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_1.0.3_macOS_x64.dmg) |
| **Linux Universal (`AppImage`)** | Ubuntu, Fedora, Arch, Mint & all x86_64 distros | `AuraPDF_1.0.3_linux_x86_64.AppImage` | **36.68 MB** | `14385D95...1CA67E9C8` | [⬇️ Download](https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_1.0.3_linux_x86_64.AppImage) |
| **Linux Ubuntu / Debian (`.deb`)** | Native APT package (uses system Qt 6) | `AuraPDF_1.0.3_linux_amd64.deb` | **3.77 MB** | `ED5C2B1E...CA4FBE7B9` | [⬇️ Download](https://github.com/sefianerabehi-ai/AuraPDF/releases/download/v1.0.3/AuraPDF_1.0.3_linux_amd64.deb) |

> **Full Checksums & Verification:** Complete SHA-256 hashes are published on the [v1.0.3 Release page](https://github.com/sefianerabehi-ai/AuraPDF/releases/tag/v1.0.3) and on the [Official Website](https://aurapdf-three.vercel.app/).
> **Automated Quality Proof:** All 6 builds across Windows, macOS (`arm64` & `x64`), and Linux passed **`19 / 19` automated unit & UI tests** (`95 / 95` total passes).

---

## Key Features

- **Ultra-Fast Native C++ Engine:** Launches maximized and ready to read, with fluid continuous vertical scrolling, full keyboard navigation (`Arrows`, `Page Up/Down`, `Space`, `Home/End`), a sleek elevated multi-tab document bar, and a collapsible thumbnails sidebar (`F9` / `Ctrl+B`).
- **Smart Memory Footprint (`<= 90 MB`):** Virtualized on-demand page rendering enforces a strict total footprint budget (installed app + language pack + cache/temp `<= 90 MB`) with a live status bar gauge and one-click cache cleanup.
- **Direct Text Selection, Copy & Multilingual Search:** Highlight and copy PDF text directly with `Ctrl+C` (no screenshots needed) with Unicode NFKC normalization for clean Arabic, English, and French text, plus instant full-document search with one-click clear and `Esc` exit.
- **Complete PDF Editing & Draggable Sticky Notes:** Highlight, Underline, Freehand Pen, Text Boxes, Signatures, Form Filling, Watermarks, Region/Full-Page Snapshots, Page Organization (rotate/reorder/delete), Local Merge/Split/Compress/Protect, freely draggable Sticky Notes with rich right-click context menus, Undo/Redo, and a floating Active Tool Bar for clean one-click tool exit.
- **Smart Assistant (Gemini AI):** Optional built-in AI sidebar to explain topics, summarize documents, translate passages, and solve exercises directly inside your PDF—strictly on-demand using your own Google AI Studio API key.
- **Independent Modes & Color Themes:** Switch live (zero restart) between **Light**, **Dark**, and **Auto (System)** appearance modes paired independently with **7 Color Themes** (*Neon Violet*, *Ocean Blue*, *Emerald Green*, *Royal Aurora*, *Warm Amber*, *Crimson Rose*, and *Graphite Slate*).
- **89 Languages & Native RTL Support:** Instant interface localization across English, Arabic (with full right-to-left layout mirroring), French, German, Spanish, Turkish, Russian, and 82+ additional languages.
- **Print Studio, Windows Share & Auto-Updater:** Live-preview Print Studio (custom page ranges, portrait/landscape, paper sizes, copies, duplex), native Windows Share & `Ctrl+V` file-copy integration, automatic Windows `.pdf` default viewer registration, and built-in GitHub Releases auto-update notifications with in-app installer download.

---

## Installation & System Requirements

### Supported Platforms
- **Windows:** 64-bit (`x64`) or 32-bit (`x86`)
- **macOS:** macOS 12+ on Apple Silicon (`M1/M2/M3/M4`) or Intel (`x64`)
- **Linux:** Any 64-bit (`x86_64`) distribution via `.AppImage` or Ubuntu/Debian via `.deb`
- **Disk Space:** Under **90 MB** total (including app, all 89 languages, and live cache cap)
- **Internet Connection:** Optional (100% offline PDF reading & local processing; internet is used only when checking for updates or invoking Smart Assistant)

### Quick Install
- **Windows:** Download and run the `.exe` installer *(if Windows SmartScreen shows a first-run notice, click **More info → Run anyway**)*.
- **macOS:** Open the `.dmg`, drag **AuraPDF.app** into **Applications**, and on first launch right-click **AuraPDF.app → Open** *(or run `xattr -cr /Applications/AuraPDF.app` once)*.
- **Linux (AppImage):** `chmod +x AuraPDF_1.0.3_linux_x86_64.AppImage && ./AuraPDF_1.0.3_linux_x86_64.AppImage`
- **Linux (`.deb`):** `sudo apt install ./AuraPDF_1.0.3_linux_amd64.deb`

---

## Feedback, Bug Reports & Contact

Have a suggestion, found a bug, or want to request a feature? Please [open a GitHub Issue](https://github.com/sefianerabehi-ai/AuraPDF/issues).

- **Official Website:** https://aurapdf-three.vercel.app/
- **Author & Developer:** Sefiane Rabehi
- **Email:** [rabehisefiane@gmail.com](mailto:rabehisefiane@gmail.com)
- **License:** Proprietary Freeware — see [LICENSE](LICENSE) for full terms.

---

<div align="center">
  <sub>&copy; 2026 Sefiane Rabehi. All rights reserved.</sub>
</div>
