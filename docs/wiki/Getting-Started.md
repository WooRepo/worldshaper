# Getting Started

## Requirements

- [Node.js](https://nodejs.org/) 18 or newer (the project uses ES modules and top-level `await`).
- npm.
- A modern browser (for the map viewer).

## 1. Install dependencies

```bash
git clone https://github.com/WooRepo/worldshaper.git
cd worldshaper
npm install
```

> `package.json` currently contains unresolved merge-conflict markers, so `npm install` fails until they are removed. See [[Known Issues]].

Packages that matter at runtime:

| Package | Used by | Purpose |
| --- | --- | --- |
| `simplex-noise` | `perlin-gen.js` | 2D noise for terrain |
| `sharp` | `perlin-gen.js`, `voronoi.js` | Writes the PNG and the deep-zoom tiles |
| `gpu.js` | `voronoi.js` | GPU kernels for the Voronoi effect |
| `seedrandom` | `voronoi.js` (imported) | Seeded RNG (not used yet) |
| OpenSeadragon 4.1.0 | `index.js` (loaded from CDN) | Zoomable map viewer |

## 2. Generate a world

On Windows, double-click **`runall.bat`**. On any OS:

```bash
node history.js && node perlin-gen.js
```

This:

1. Prints a new civilization history to the terminal (see [[Civilization History]]).
2. Picks a random [[Planet Presets|planet preset]] and renders the terrain (see [[Map Generation]]).
3. Writes `worldMap.png` and the deep-zoom tile set `worldMap.dzi` + `worldMap_files/`.

Rendering 8.3 million pixels on the CPU takes a few seconds to a minute.

## 3. View it

The viewer loads tiles with `fetch`, so open it through a local web server, not `file://`:

```bash
npx serve .          # or: python3 -m http.server
```

Open the printed URL (e.g. `http://localhost:3000`).

### Controls

| Action | Control |
| --- | --- |
| Zoom | Mouse wheel / pinch |
| Pan | Click and drag |
| Read planet history | **Ctrl+Shift+I** → Console |

The browser runs its own copy of `history.js`, so the history in the console is a new roll, different from the one printed in step 2.
