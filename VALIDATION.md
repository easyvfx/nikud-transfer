# Validation

Checked on Windows on 2026-11-30.

- Inline JavaScript parses and the page loads in headless installed Chrome with no uncaught JavaScript errors.
- The stress-preview button populates Hebrew letter/mark combinations.
- All eight embedded Python modules parse successfully.
- A local execution of the actual embedded `nk_api.run` engine with fontTools 4.69.1 processed two original geometric TrueType test fonts.
- The test copied five mark glyphs, wrote a readable output TrueType font with GPOS, and recalculated four base-anchor rows.
- A destination letter's compiled outline was unchanged; the output mark mapping pointed to the transferred `nk.*` glyph.
- `docs/images/interface.png` was captured from the application's stress-preview state without loaded fonts. The four other screenshots were supplied by the owner.

The local engine check does not test CDN loading through Pyodide or every browser's font shaping. Complex production fonts, outline transfer, variable fonts, and all manual-anchor combinations were not exhaustively tested. No font files are bundled. No hard-coded credentials were detected in the supplied source.

The published `index.html` is byte-for-byte the supplied HTML file.
