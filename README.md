# ORDECK

ORDECK is an all-in-one creative suite running entirely in the browser — no backend, no build step. It bundles three studios:

- **Tidal Beat** — a step-sequencer DAW with real Web Audio synthesis, sample import, per-track FX, multi-pattern arrangement, mixing, recording, and WAV export.
- **Visual Studio** — a CapCut/Grease-Pencil-style layer-based video & animation editor with a timeline, keyframing, image/video import, and WebM export.
- **Dev Studio** — a lightweight code editor that actually runs what you write: JavaScript executes in a sandbox, HTML/CSS render live, and Python runs for real via [Pyodide](https://pyodide.org).

## Project structure

```
.
├── index.html        # page shell + markup
├── css/
│   └── style.css     # all styles
├── js/
│   └── app.js        # all application logic
└── README.md
```

## Running locally

This is a static site — no build tools or dependencies required. Because it uses `fetch`-like browser APIs (Web Audio, MediaRecorder, file inputs), open it through a local server rather than via `file://`:

```bash
# any static server works, e.g.:
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or whichever port your server prints).

## Notes

- Projects are kept in memory for the current browser session only; closing the tab clears them. There is no backend/database in this version.
- Python execution downloads the Pyodide runtime from a CDN on first run, so it needs an internet connection the first time you run Python code.
- Icons are loaded from the Tabler Icons CDN (linked in `index.html`); if you need a fully offline build, vendor that stylesheet locally too.

## Developer

Shayne M. Mwaniki
