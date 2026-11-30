# Third-party components

The HTML embeds this project's Python source and loads external runtime packages on demand. It does not bundle their distributions.

| Component | Role | Upstream / license |
| --- | --- | --- |
| Pyodide 0.27.7 | Python runtime in the browser, via jsDelivr | https://github.com/pyodide/pyodide — MPL-2.0 and component licenses |
| fontTools | Read, modify, and write OpenType/TrueType fonts | https://github.com/fonttools/fonttools — MIT |
| NumPy | Runtime package loaded by the application | https://github.com/numpy/numpy — BSD-3-Clause |

## Bundled source font

`assets/fonts/HebrewSRShevaNa.ttf` is the unchanged source font supplied by easyvfx. The same bytes are embedded in `index.html` for direct-file usage. Its embedded licensing record identifies copyright (c) 1997–2007 SIL International for the font software under SIL Open Font License 1.1, with Reserved Font Names “SIL” and “Ezra”, and copyright (c) 2003 & 2007 Ralph Hancock and John Hudson for Hebrew layout intelligence under MIT/X11. Full notices and license texts from that record are reproduced in [LICENSE-HebrewSRShevaNa.txt](assets/fonts/LICENSE-HebrewSRShevaNa.txt).

Other fonts are user-provided. Font software is not relicensed under the application's MIT license. The four example comparison screenshots were supplied by easyvfx for public demonstration. The project license covers original contributions and does not relicense third-party fonts or text shown in them.
