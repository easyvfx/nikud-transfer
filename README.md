# Nikud Transfer · מעביר ניקוד וטעמים

A free, open-source browser tool for transferring Hebrew niqqud and cantillation glyphs and OpenType positioning from a source font to a destination font, with visual anchor editing.

![Source, destination before, and destination after transfer](docs/images/transfer-comparison-1.png)

## Start using it

1. Download this repository with **Code → Download ZIP** and extract it.
2. Open `index.html` in a current desktop browser. Internet access is needed to load the Python runtime and packages.
3. Choose a **source font** with the marks/positioning you want and a **destination font** to receive them.
4. Select the marks to transfer, adjust scale and offsets if needed, then click **העבר ניקוד**.
5. Compare source, original destination, and output in the live preview. Select a letter or base mark to adjust individual anchors.
6. Download the resulting font from the output controls. Test it with real Hebrew text in your intended application.

No build step, server account, API key, or paid subscription is required. For local hosting, run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## What it does

- Transfers selected vowel and cantillation glyphs and relevant OpenType layout rules.
- Recalculates anchors for the destination letter shapes, with manual anchor corrections.
- Supports separate upper/lower offsets, mark scaling, and output family naming.
- Offers Hebrew sample text, letter/mark stress previews, and contextual combinations.
- Includes sheva-na handling using U+05C8 and an optional U+0328 mapping.
- Also includes outline-transfer controls for selected characters.

The main transfer output uses TrueType `glyf` outlines. Input controls accept TTF/OTF/WOFF/WOFF2, but actual support depends on outline type and font structure; a filename extension alone does not ensure compatibility. Complex layout tables, variable fonts, and shaping differences need review in the target application. U+0328 is a compatibility mapping and can change the normal ogonek glyph in the output.

## Example gallery

These screenshots were supplied by easyvfx from working transfer sessions. In each, the rows show **source**, **destination before**, and **destination after**. The fonts used in those sessions are not bundled.

![Comparison 2](docs/images/transfer-comparison-2.png)
![Comparison 3](docs/images/transfer-comparison-3.png)
![Comparison 4](docs/images/transfer-comparison-4.png)

## How it runs

All font processing runs in the browser using Pyodide 0.27.7, fontTools, and NumPy. The application loads Pyodide/packages from jsDelivr; font bytes are passed to Pyodide's in-memory filesystem. The supplied application code does not upload your font files to a server. External CDN requests still occur to load the runtime.

Eight Python modules are embedded in `index.html` as the `MODULES` object: preparation, anchors, glyphs, layout, core transfer, API, outlines, and sheva-na support. The HTML file is the complete application source.

## Font rights and dependencies

Use source and destination fonts whose licenses permit the intended copying, modification, embedding, and redistribution. This tool's license does not grant rights to font outlines or override reserved font names. Give modified fonts a compliant family name where their license requires it. No font files are bundled.

See [THIRD_PARTY.md](THIRD_PARTY.md) for dependency information.

## Related projects

- [Hebrew Book Editor](https://github.com/easyvfx/hebrew-book-editor)
- [Blender TTF Glyph Editor](https://github.com/easyvfx/blender-ttf-glyph-editor)

## Contributing and license

Issues and pull requests are welcome. Include browser version, reproduction steps, and fonts only when their licenses permit sharing. Original project code and documentation use the [MIT License](LICENSE); dependencies and imported fonts retain their own licenses.

## עברית בקצרה

כלי חינמי ובקוד פתוח להעברת ניקוד וטעמים בין גופנים. פתחו את `index.html`, בחרו גופן מקור וגופן יעד, העבירו סימנים ובדקו את התוצאה. ניתן לתקן עוגנים ידנית. העיבוד נעשה בדפדפן; דרוש חיבור לרשת לטעינת מנוע Python. שימו לב לרישיונות הגופנים לפני הפצה של גופן ששונה.
