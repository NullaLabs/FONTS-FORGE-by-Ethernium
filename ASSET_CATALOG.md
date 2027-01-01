# FONTS FORGE — Repository Asset Catalog

This catalog defines the active project layout and records retained historical material. It does not grant additional rights; the governing terms remain in `LICENSE.txt`.

## Canonical active implementation
- `font_forge/`: current Python compiler, vision/vector pipelines and local studio.
- `configs/`: current JSON configuration files.
- `tools/`: current engineering tools, calibration utilities, validation, analysis and build helpers.
- `tests/`: automated regression suite collected by `pytest.ini`.
- `pyproject.toml`, `requirements.txt`, `pytest.ini`: package metadata, dependencies and test configuration.
- `.github/workflows/quality.yml`: CI quality gate for the supported package.
- `INICIAR_FONT_FORGE.bat`, `build.bat`, `build_ethernium.py`: local Windows launcher and build entry points.

## Documentation and project-facing material
- `README.md`: public product overview and quickstart.
- `INSTALL.html`, `USING_FONT_FORGE.md`, `PROJECT_CONTEXT.md`: installation, usage and engineering context.
- `CHANGELOG.md`, `PROJECT_METADATA.json`, `CONSOLIDATION_AUDIT.md`: change record, observed metadata and append-only audit.
- `docs/`: catalogues, presentations, generated reports and project evidence.
- `badges/`, `github_social_preview.png`, `icon.ico`, `logo_emblem.png`: public visual identity.

## Current distributable assets
The root `Ethernium_Sym.*` files are the current published font set. Root HTML pages provide font preview, ASCII, Unicode conversion and presentation tooling. Root specimen sheets are canonical build inputs/examples.

## Historical archives
- `archive/legacy-font-creator/`: files from the former `ETHERNIUM FONT CREATOR/` directory whose content differs from the active canonical implementation, plus the unique `README_CREATOR.md`.
- `archive/legacy-font-distribution/`: superseded `.ttf`, `.woff`, `.woff2`, README, build report and glyph atlas from the former `ETHERNIUM FONT/` directory.

Files identical by Git blob SHA to a current canonical path were not duplicated into `archive/`; they remain in the active tree. The entire original directory structure remains recoverable from branch `backup/pre-consolidation-2027-01-01/main` and from Git history.

## License status
The custom Ethernium Sym license is restrictive and is **not MIT / not an OSI-approved Open Source license**. Do not relabel this repository as Open Source without an approved license decision and complete rights review for source, fonts and bundled assets.
