# FONTS FORGE — Getting Started

FONTS FORGE converts a raster specimen sheet into a font. You can use the visual studio to inspect and correct glyph rows, or build repeatably from a saved JSON configuration.

## Requirements

- Python 3.10 or newer.
- A specimen image containing clearly separated glyphs.
- Windows, macOS or Linux with a supported Python environment.

Install the project from the repository root. This is the canonical installation path because it reads the complete dependency list from `pyproject.toml`:

```bash
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

## Start the visual studio

```bash
font-forge studio
```

The studio opens in your browser at [http://127.0.0.1:8730](http://127.0.0.1:8730). If the browser does not open automatically, navigate to that address.

On Windows, you can also launch `INICIAR_FONT_FORGE.bat` from the repository folder.

## Prepare a specimen sheet

For the most reliable detection:

- Use a high-contrast background and glyphs.
- Keep glyphs separated and arranged in clear rows.
- Avoid touching or overlapping characters.
- Use consistent row order.
- Know the exact character sequence represented by each row.

PNG, JPG, WEBP and BMP inputs are supported by the current studio guide. Complex scripts may require explicit row mappings and manual review.

## Build a font in the studio

1. Drop the specimen image into the studio.
2. Review detected rows, glyph boxes and baselines.
3. Enter the exact character sequence for each row.
4. Correct row boundaries or baselines when needed.
5. Set the font metadata and build.
6. Inspect the preview and download the generated files.

The studio saves the build configuration alongside its output. Keep the source image and configuration together so the font can be rebuilt later.

## Build from the command line

Build the bundled Ethernium Sym configuration:

```bash
font-forge build
```

Build a custom configuration:

```bash
font-forge build path/to/config.json
```

The equivalent Python module entry point is:

```bash
python -m font_forge build path/to/config.json
```

## Outputs

The compiler can generate:

- TrueType: `.ttf`
- Web Open Font Format: `.woff`
- Web Open Font Format 2: `.woff2`
- A JSON build configuration for repeatable compilation

Review the generated font in more than one application before distributing it. Character coverage, spacing, kerning and rendering quality depend on the specimen and configuration.

## Run tests

```bash
pytest
```

## Further documentation

- [Main README](../README.md)
- [Builder's field guide](../USING_FONT_FORGE.md)
- [Installation guide for Ethernium Sym](../INSTALL.html)
- [Changelog](../CHANGELOG.md)
- [Roadmap](../ROADMAP.md)
