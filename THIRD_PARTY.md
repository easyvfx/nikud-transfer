# Third-party components

The HTML embeds this project's Python source and loads external runtime packages on demand. It does not bundle their distributions.

| Component | Role | Upstream / license |
| --- | --- | --- |
| Pyodide 0.27.7 | Python runtime in the browser, via jsDelivr | https://github.com/pyodide/pyodide — MPL-2.0 and component licenses |
| fontTools | Read, modify, and write OpenType/TrueType fonts | https://github.com/fonttools/fonttools — MIT |
| NumPy | Runtime package loaded by the application | https://github.com/numpy/numpy — BSD-3-Clause |

Font files are user-provided and are not covered by the application's MIT license. The four example comparison screenshots were supplied by easyvfx for public demonstration. The project license covers original contributions and does not relicense any third-party fonts or text shown in them.
