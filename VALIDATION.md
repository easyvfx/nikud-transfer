# Validation

Checked on Windows on 2026-11-30.

- Inline JavaScript parses and the page loads in headless installed Chrome with no uncaught JavaScript errors.
- The stress-preview button populates Hebrew letter/mark combinations.
- All eight embedded Python modules parse successfully.
- A local execution of the actual embedded `nk_api.run` engine with fontTools 4.69.1 processed two original geometric TrueType test fonts.
- The test copied five mark glyphs, wrote a readable output TrueType font with GPOS, and recalculated four base-anchor rows.
- A destination letter's compiled outline was unchanged; the output mark mapping pointed to the transferred `nk.*` glyph.
- `docs/images/interface.png` was captured from the application's stress-preview state without loaded fonts. The four other screenshots were supplied by the owner.

The local engine check does not test CDN loading through Pyodide or every browser's font shaping. Complex production fonts, outline transfer, variable fonts, and all manual-anchor combinations were not exhaustively tested. No hard-coded credentials were detected in the supplied source.

## Bundled Hebrew SR Sheva Na source font

The application now initializes its source input with the owner-supplied Hebrew SR Sheva Na font. The font file is unchanged: SHA-256 `4963f72f6410ae641a8781fdf3bd8dd798232158579eb4607a7e9cc0e1bd1463`. The HTML's embedded font bytes match the separate `.ttf` file.

Browser checks passed with all HTTP/HTTPS requests blocked: opening the HTML directly from disk loads the default source and renders its font; selecting a destination enables transfer; selecting another source replaces the default; reloading restores the bundled source. No uncaught JavaScript errors occurred.

A local run of the actual embedded Python engine transferred the bundled source to the geometric destination test font, producing a readable TrueType output with 58 copied mark glyphs, 52 Unicode mappings, and 328 recalculated anchor rows. fontTools emitted coverage-order warnings while reading layout data; processing completed. The supplied donor font is preserved rather than rewritten.

The HTML changes are limited to the bundled-source initialization, shared input-loading code, and the source-font/license note. The Python transfer engine is unchanged.
