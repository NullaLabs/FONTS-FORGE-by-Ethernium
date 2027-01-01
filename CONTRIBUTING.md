# Contributing to FONTS FORGE

Contributions are welcome when they improve reproducibility, typographic correctness, usability or documentation.

## Read first

- [Getting Started (English)](docs/GETTING_STARTED.md)
- [Primeros pasos (Español)](docs/GETTING_STARTED.es.md)
- [Builder's field guide](USING_FONT_FORGE.md)
- [Project roadmap](ROADMAP.md)
- [License](LICENSE.txt)

## Development setup

Use Python 3.10 or newer. From the repository root:

```bash
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

## Checks

Run the regression suite and build the package:

```bash
pytest -q
python -m build
```

For a user-facing change, also verify the relevant workflow manually:

1. Launch `font-forge studio`.
2. Load a representative specimen sheet.
3. Review glyph segmentation and baseline correction.
4. Build the font and inspect its preview.
5. Confirm the generated files and saved configuration are present.

Use test fixtures that are redistributable. Do not commit specimen sheets, fonts or artwork whose rights are unclear.

## Technical expectations

- Keep the studio and CLI on the same compiler path.
- Preserve saved configuration compatibility unless a migration is documented.
- Add regression tests for segmentation, metrics, glyph mapping and font-table changes.
- Treat Unicode coverage, shaping and kerning as separate capabilities; do not claim support for a script based only on successful outline extraction.
- Keep generated outputs out of source changes unless they are intentional, reviewed deliverables.

## License boundary

This repository uses the custom Ethernium Sym Font License, not an OSI-approved Open Source license. Review [LICENSE.txt](LICENSE.txt) before contributing or reusing code, fonts, specimen generators or design assets. The license contains specific restrictions on standalone resale and redistribution. If a proposed contribution raises a rights or ownership question, clarify it with the project maintainer before submitting it.

## Reporting a problem

A useful report includes the operating system, Python version, installation method, input image characteristics, configuration file (with private data removed), exact command and full error output. For visual defects, include a minimal specimen that you are permitted to share.
