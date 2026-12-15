# Hydrobase

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)
![Status](https://img.shields.io/badge/release-v0.1.0--alpha.1-orange)

**Fast software for hydrographic survey, terrain modelling, and dredging execution** — bathymetry, grids, cross-sections, and volumes, built in Rust with GPU-accelerated map rendering.

> **About this project:** Hydrobase is an independent passion project born out of years of hands-on experience with various survey and terrain modelling packages in the maritime industry. The goal is to bring together the best ideas and workflows from all of them into one fast, clean, and modern application.

---

### ⬇️ Download
Head over to the **[Releases page](https://github.com/jobvdnoort/hydrobase-releases/releases)** to download the latest installer:
* **Windows (ARM64 & x64):** `Hydrobase-0.1.0-alpha.1-windows-....msi`
* **macOS (Apple Silicon):** `Hydrobase-0.1.0-alpha.1-macos.dmg`
___

### 🖥️ Screenshots

Color legend editor:
<img width="658" height="767" alt="Screenshot 2026-12-15 at 19 59 38" src="https://github.com/user-attachments/assets/bc76bbb8-2065-4d72-ae39-fdc8059b1027" />

Quick cross-section tool:
<img width="1152" height="810" alt="Screenshot 2026-12-15 at 20 00 54" src="https://github.com/user-attachments/assets/f3dea369-c2a6-41c8-909e-9d46476a381c" />

Quick volume tool:
<img width="1150" height="807" alt="Screenshot 2026-12-15 at 20 01 36" src="https://github.com/user-attachments/assets/4b5536cf-5a63-4336-896f-bd7d1152a344" />

Quick cross-section tool with quick volume:
<img width="1152" height="811" alt="Screenshot 2026-12-15 at 20 02 08" src="https://github.com/user-attachments/assets/bf8b4053-0253-4bd6-aacb-b9ed56de96c4" />

Project explorer:
<img width="1120" height="648" alt="Screenshot 2026-12-15 at 20 02 35" src="https://github.com/user-attachments/assets/e08c2d2f-63fd-4121-93c4-2c302b242fcb" />

---

## What's in this alpha release?

* **Project Storage (`.hydrodb`):** Single-file local SQLite project databases with immutable versions, full provenance tracking, and undo/redo.
* **Import & Imagery:** Import `XYZ` / `CSV` / `TXT`, uncompressed `LAS` (1.2–1.4), and tiled `GeoTIFF` files (both elevation models and RGBA imagery), including multi-file import into a single surface.
* **Geodesy & Basemaps:** Built-in **RDNAPTRANS™2018** transformations, the *Coordinate Converter*, and optional background maps (OpenStreetMap, PDOK BRT-Achtergrondkaart, and PDOK Aerial Imagery).
* **Analysis & Editing:**
  * *Quick cross-section* with a live profile strip, difference readout ($A - B$), and a detachable window (*Pop out*).
  * *Quick volume* within temporary areas or *Polygon Sets* (cut, fill, and net volumes).
  * *Interpolate / Fill gaps* (IDW, TIN Linear, Natural Neighbour, and Minimum Curvature).
  * Live GPU difference view, customizable colour scales, and the *Project Explorer* with a recoverable trash bin.

---

## Roadmap — What's next?

This is an actively growing project. Without fixed release dates, the following features are planned:

* **Near term:**
  * *Projection Editor* for custom coordinate systems and geoid models.
  * *Surface Calculator* to combine surfaces and channels using formulas.
  * Tidal correction using imported tide series.
  * Importing new survey data directly as a new version of an existing dataset.
* **Next up (dredging & terrain models):**
  * Main survey workflow to update a continuous seabed model with progress surveys.
  * Comprehensive volume reports per dredging section (including overdepth, tolerances, and export to PDF/Excel).
  * Cross-section sets along an alignment with chainage, plus contour generation.
  * TIN triangulation with breaklines, a TIN editor, and export to machine guidance systems (including LandXML).
* **Longer term:**
  * 3D viewport supporting large point clouds (`LAZ`) and aerial imagery.
  * Server and web interface for sharing projects and published versions live across a team.

---

## Installation Instructions

### Windows
1. Download the `.msi` installer from the [Releases page](https://github.com/jobvdnoort/hydrobase-releases/releases).
2. Double-click the file to install Hydrobase to `C:\Program Files\Hydrobase\` (includes a Start Menu shortcut and `.hydrodb` file association).
3. **Windows SmartScreen:** Because this is an independent hobby project signed with a self-signed certificate, Windows may display a warning on first launch. Click **More info** → **Run anyway**.

### macOS
1. Download the `.dmg` disk image from the [Releases page](https://github.com/jobvdnoort/hydrobase-releases/releases).
2. Open the `.dmg` file and drag **Hydrobase** into your **Applications** folder.
3. **macOS Gatekeeper:** On first launch, **right-click** (or `Control` + click) **Hydrobase** in *Applications* and choose **Open** (or allow it once via *System Settings → Privacy & Security*).

---

## Where are my projects stored?

* **Windows:** `Documents\Hydrobase\<project-name>.hydrodb`
* **macOS:** `~/Documents/Hydrobase/<project-name>.hydrodb`

> **Feedback & Bug Reports:** Run into an error or have practical feedback from the field? Click the notification log in the bottom status bar of Hydrobase or open an issue on this page.
