# WORLDSHAPER Wiki

> *Lost in space, you discover strange worlds.*

WORLDSHAPER is a procedural world generator. Each run creates:

- **A planet map** – a 3840×2160 terrain image built from layered simplex noise, coloured by one of five planet presets, and shown in a zoomable deep-zoom viewer.
- **A civilization history** – a randomly generated species, its stats, its rulers and two story events (one from early history, one from recent history).

## Pages

| Page | What it covers |
| --- | --- |
| [[Getting Started]] | Installing dependencies and generating your first world |
| [[Map Generation]] | How `perlin-gen.js` turns noise into terrain |
| [[Planet Presets]] | The five colour palettes a planet can roll |
| [[Civilization History]] | How `history.js` builds species, stats and story events |
| [[Map Viewer]] | The OpenSeadragon viewer in `index.html` / `index.js` |
| [[Voronoi Effect]] | The experimental GPU shatter animation in `voronoi.js` |
| [[Project Structure]] | What every file and folder in the repo does |
| [[Known Issues]] | Current bugs and loose ends, with suggested fixes |

## Quick start

```bash
npm install
node history.js && node perlin-gen.js   # same as runall.bat
npx serve .                             # then open the page in a browser
```

Scroll to zoom the map. Open DevTools (**Ctrl+Shift+I**) → **Console** to read the planet's history.
