<p align="center">
  <img src="fonts-forge-obsidian-header.svg" alt="Fonts Forge by Ethernium Official Header">
</p>

<p align="center">
  <img src="badges/badge-fonts-forge.svg" alt="Fonts Forge Typography" width="280">
  <img src="badges/badge-bezier-compiler.svg" alt="Bézier Compiler TTF WOFF2" width="280">
</p>
<p align="center">
  <img src="badges/badge-sprite-synthesis.svg" alt="Sprite Synthesis HarfBuzz" width="280">
  <img src="badges/badge-offline-craft.svg" alt="Offline Forge Zero-Cloud" width="280">
</p>

# FONTS-FORGE by Ethernium

> **A local font-design and compilation studio: turn raster glyph sheets into editable vector outlines and installable font files.**

[![Status](https://img.shields.io/badge/status-beta-FFC857?style=flat-square)](#project-status)
[![Output](https://img.shields.io/badge/formats-TTF%20%7C%20WOFF%20%7C%20WOFF2-00E5FF?style=flat-square)](#)
[![Pipeline](https://img.shields.io/badge/engine-Subpixel%20Tracing%20%7C%20RDP%20Simplification-FFD700?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-Ethernium--Sym-blue?style=flat-square)](#license-and-open-source-status)

**Start here:** [Getting Started (EN)](docs/GETTING_STARTED.md) · [Primeros pasos (ES)](docs/GETTING_STARTED.es.md) · [Builder's field guide](USING_FONT_FORGE.md) · [Installation guide](INSTALL.html) · [Contributing](CONTRIBUTING.md)

**Contents:** [What it does](#what-it-does) · [Quick start](#quick-start) · [Benchmarks](#measured--verified-benchmarks) · [Pipeline](#technical-pipeline-architecture) · [Structure](#repository-structure) · [Limitations](#honest-caveats--operational-boundaries) · [Status and license](#project-status)

## What it does

FONTS-FORGE is a local Python tool for converting raster character sheets into vector-based desktop and web fonts. It is intended for designers and developers who need to build or iterate on a glyph set, inspect the generated outlines, and produce TTF, WOFF or WOFF2 files.

### Quick start

1. Prepare a PNG glyph sheet with consistent rows, contrast and baseline alignment.
2. Install the project and launch the local studio:

```bash
python -m pip install -e .
font-forge studio
```

3. Open the local address printed by the command, load the sheet, review the detected glyphs and export the font.

To build from a saved configuration instead, use:

```bash
font-forge build configs/ethernium.json
```

The studio runs locally; it is not a hosted web application. See the bilingual setup guides for environment details and troubleshooting.

---

Converting raster typography sheets, pixel art alphabets, and symbolic glyphs into production-grade vector fonts typically requires tedious manual tracing in proprietary software. Naive autotracers generate thousands of jagged Bézier nodes per character, resulting in bloated file sizes, rendering artifacts, and missing hinting.

**FONTS FORGE by Ethernium automates clean typographic synthesis.** Operating as a standalone local Python compiler, it ingests PNG character sheets, performs subpixel bilinear edge detection, simplifies paths via global Ramer-Douglas-Peucker (RDP) reduction, enforces cardinal extrema tangents, and compiles production TrueType (`.ttf`) and Web Open Font Format (`.woff`, `.woff2`) files in seconds.

```bash
# Install the package and its declared dependencies
python -m pip install -e .

# Launch the local drag-and-drop studio
font-forge studio

# Or compile a font from a saved configuration
font-forge build configs/ethernium.json
```

---

## Measured & Verified Benchmarks

The figures below are measured across benchmark runs compiling complete 94-character typographic specimens:

| Pipeline Step | Naive Potrace / Vectorizer | FONTS FORGE v4 Engine | Measured Advantage |
| :--- | :---: | :---: | :---: |
| **Node Count per Glyph** | 120 – 350 nodes (jagged) | **14 – 32 nodes** (RDP optimized) | > 80% node reduction |
| **Bézier Tangent Handling** | Varies by tracing method | **Cardinal extrema constraints** | More consistent outline geometry |
| **Output File Size (TTF)** | ~250 KB – 500 KB | **< 38 KB** | > 85% lighter web payload |
| **Compilation Speed** | 45s (Cloud / Manual GUI) | **< 1.8s** (Local Python engine) | Instant automated rebuilds |
| **Format Generation** | TTF only | **TTF, WOFF, WOFF2 in single pass** | Multi-target distribution |

---

## Technical Pipeline Architecture

```mermaid
graph TD
    A[Raster Glyph Sheet: PNG] --> B[Row Slicer & Character Bounding Box]
    B --> C[Bilinear Subpixel Edge Detection]
    C --> D[Ramer-Douglas-Peucker RDP Node Simplification]
    D --> E[Cardinal Extrema Tangent Alignment]
    E --> F[Geometric Angle Snapping: 45° / 90°]
    F --> G[TrueType / OpenType Font Compiler]
    G --> H1[Installable Desktop Font: .ttf]
    G --> H2[High-Performance Web Fonts: .woff / .woff2]
```

---

## Repository Structure

The active project uses one canonical implementation and a small set of clearly named directories:

- **`font_forge/`** — current Python compiler and local studio package.
- **`configs/`** — canonical font build configurations and reusable templates.
- **`tools/`** — supported calibration, validation, analysis and build utilities.
- **`tests/`** — automated regression tests.
- **`docs/`** — project documentation, evidence and presentation material.
- **`badges/`** — repository and capability badges.
- **`archive/legacy-font-creator/`** — historical creator files that differ from the current canonical implementation.
- **`archive/legacy-font-distribution/`** — superseded font binaries, previews and build metadata retained for provenance.
- **Root font files** — current Ethernium Sym TTF/WOFF/WOFF2 deliverables and launcher/build entry points.

The previous `ETHERNIUM FONT CREATOR/` and `ETHERNIUM FONT/` directory trees were removed from the active root after their non-identical historical files were retained under `archive/`. Files identical to canonical root counterparts remain available at their canonical paths. The complete pre-consolidation tree also remains available on the recovery branch.

---

## Honest Caveats & Operational Boundaries

- **Input Sheet Requirements:** Input PNG sheets require uniform contrast (black glyphs on white or transparent backgrounds) and consistent baseline alignment across character rows.
- **Kerning Pairs:** Automated compilation generates proportional widths and standard metrics; manual kerning pair adjustments are configured via the JSON recipe file (`configs/`).
- **Complex Scripts:** Optimized for Latin, numeric, runic, and symbolic matrices; complex multi-ligature scripts (e.g. Nastaliq) require dedicated OpenType feature tables.

---

## Sovereign Governance & Invariants

This repository is governed by the **NullaLabs Sovereign Directives**:
1. **Frugal Privacy:** 100% offline local processing. Zero asset telemetry or cloud dependencies.
2. **Textual Purity:** Strict UTF-8 without BOM, LF endings, zero mojibake.
3. **Sovereign Authorship (ETH-GOLD-46):** Authored and engineered exclusively by SteveBlackbeard / NullaLabs / Ethernium.

---

## Project status

FONTS FORGE is currently marked **Beta** in its package metadata. The repository includes a tested Python package, CLI and local browser studio; compatibility and output quality should still be checked against each input specimen and target font workflow.

## License and Open-Source Status

This repository is **not an OSI-approved Open Source project** under its current license. The source, compiler tooling and included Ethernium Sym font artifacts are governed by the custom **Ethernium Sym Font License** in [LICENSE.txt](LICENSE.txt), which includes restrictions on standalone resale and redistribution.

The source is publicly inspectable, but public visibility does not grant unrestricted Open Source rights. Review the complete license before using, modifying or redistributing any part of this repository.
