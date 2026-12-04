# M-Discover: final version (2026-12-04)

A frozen copy of the built pages. Every file is self-contained HTML, so you can open it by double-clicking.

| File | What it is |
|---|---|
| `app.html` | Production UI (no test tasks) |
| `keyflow.html` | Key-flow showcase: 8 screens in phone mockups, for slides. Needs `app.html` in the same folder |
| `index.html` | Test hub linking the three test flows, the full journey and the production UI |
| `flow1.html`, `flow2.html`, `flow3.html`, `all-flows.html` | Usability-test versions |

To edit, change the files in `../../src/` and run `python3 build.py`. Then copy `docs/` here again if this snapshot should be updated.
