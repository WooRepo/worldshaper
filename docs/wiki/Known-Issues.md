# Known Issues

Found while writing this wiki (commit `4f63e3c`).

| # | Issue | Where | Fix |
| --- | --- | --- | --- |
| 1 | Unresolved merge-conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) break `npm install` | `package.json` | Keep one side of the dependencies block and delete the markers |
| 2 | Unresolved merge-conflict markers; some markup is outside `<head>`, and `<runall class="bat">` is inside a `<script>` | `index.html` | Use `preview.html` as the base, or resolve by hand |
| 3 | Viewer requests `worldmap.dzi`, but the file is `worldMap.dzi`; fails on case-sensitive servers (Linux, GitHub Pages) | `index.js` | Change to `tileSources: "worldMap.dzi"` |
| 4 | The browser and the terminal roll different histories | `history.js` | Save the history to JSON in Node and `fetch` it in the page, or add a seed |
| 5 | No seed – worlds cannot be recreated | `perlin-gen.js`, `history.js` | Use `seedrandom` for all randomness |
| 6 | `POST /run-generator` has no server, so in-page regeneration does nothing | `buttonlogic.js` | Add a small Express server (express is in one side of the conflict) that runs both scripts |
| 7 | `continent_map.png` missing; `Math.floor(points/2)` is `NaN` | `voronoi.js` | See [[Voronoi Effect]] |
| 8 | `npm start` runs Electron without a main-process file | `package.json` | Add `main.js` that opens `index.html`, or remove the script |
| 9 | Tauri config is at `src-tauri/src-tauritauri.conf.json` | `src-tauri/` | Rename to `src-tauri/tauri.conf.json` and run `npm create tauri-app` / `tauri init` |
| 10 | `"test": "test"` is not a real test command | `package.json` | Remove it or add tests |
| 11 | `syles.css` is empty and misspelled | root | Rename to `styles.css` or delete |
| 12 | Unused dependencies (`approve`, `scripts`, `noise`, `perlin-noise`, `simplex`, `canvas`) | `package.json` | Remove them |
| 13 | Advancement roll 4 always falls back to an ancient advancement | `history.js` | Roll 0–3, or add a fifth era |
| 14 | Typos in story text ("IIV", "near fff…", "a Incompetent") | `history.js` | Edit the template strings |
