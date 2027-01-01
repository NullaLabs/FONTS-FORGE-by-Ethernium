# Fonts Forge — Roadmap

This roadmap separates present capabilities from proposed work. A roadmap item is not an implementation claim or release commitment.

## Current baseline

- Python package and CLI entry point are maintained under `font_forge/`.
- JSON-driven raster specimen ingestion and font compilation are supported by the current package.
- Local browser studio and desktop/web font preview tools are included.
- Regression tests are collected from `tests/`; the GitHub quality workflow covers supported Python versions and package builds.
- The current Ethernium Sym font artifacts remain in the repository root for compatibility with existing public references.
- The project uses the custom Ethernium Sym license; it is not an OSI-approved Open Source project.

## Proposed engineering backlog

1. **Reproducible build provenance** — produce a machine-readable manifest with input-sheet hash, configuration hash, compiler/package versions and output hashes for every build.
2. **Font QA gate** — add repeatable checks for cmap coverage, glyph naming, metrics, bounding boxes, missing glyphs and font-table validity.
3. **Release packaging** — build a clean wheel/sdist and separate font-artifact bundle, each with SHA-256 checksums and documented license inclusion.
4. **Clean-environment verification** — test installation, CLI build and studio launch from a fresh environment without relying on files outside the repository.
5. **Documentation consolidation** — align README, installation instructions, CLI help and configuration examples with one canonical directory structure.
6. **Unicode/OpenType capability matrix** — document the scripts and advanced shaping features supported today, and identify unsupported cases precisely.

## Acceptance rule

Move an item to complete only when its implementation, tests and reproducible evidence are committed and the corresponding CI or local validation has passed. Do not infer completion from a design proposal or a successful build of an unrelated component.
