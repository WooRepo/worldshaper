# Project Structure

| Path | Purpose |
| --- | --- |
| `index.html` | Main page: map viewer and history console output |
| `preview.html` | Clean version of the page without merge conflicts |
| `index.js` | Creates the OpenSeadragon viewer ([[Map Viewer]]) |
| `history.js` | Civilization and history generator ([[Civilization History]]) |
| `perlin-gen.js` | Terrain generator ([[Map Generation]], [[Planet Presets]]) |
| `voronoi.js` | Experimental GPU shatter animation ([[Voronoi Effect]]) |
| `buttonlogic.js` | `run()` sends `POST /run-generator` – intended to regenerate from a button; no server handles it yet |
| `runall.bat` | `node history.js && node perlin-gen.js` |
| `worldMap.png` | Last generated map (3840×2160) |
| `worldMap.dzi`, `worldMap_files/` | Deep-zoom tiles for the last map |
| `result/` | 50 sample frames from `voronoi.js` |
| `assets/` | Images (`kitty`, `painting`, `researcher`, `turtles_or_something`) |
| `World_Shaper_Theme.mp3` | Theme music |
| `syles.css` | Empty stylesheet (name is a typo of `styles.css`) |
| `src-tauri/` | Tauri window config (work in progress) |
| `lib list.txt` | Notes on libraries used |
| `package.json` | npm metadata, scripts and dependencies |

## Data flow

```
runall.bat
 ├─ node history.js   → console: species, stats, story
 └─ node perlin-gen.js → worldMap.png + worldMap.dzi + worldMap_files/
                               │
index.html ─ index.js ─ OpenSeadragon ─┘   (zoomable map)
          └─ history.js (browser)  → DevTools console: new history
```
