# Map Viewer

Files: `index.html` (page), `index.js` (viewer setup), `preview.html` (clean copy of the page).

## How it works

`index.js` imports [OpenSeadragon](https://openseadragon.github.io/) 4.1.0 from jsDelivr and, once the page loads, creates a full-screen viewer:

```js
OpenSeadragon({
  id: "openseadragon-viewer",
  prefixUrl: "https://cdnjs.cloudflare.com/ajax/libs/openseadragon/4.1.0/images/",
  tileSources: "worldmap.dzi",
  maxZoomLevel: 80,
});
```

OpenSeadragon reads the Deep Zoom descriptor (`worldMap.dzi`) and loads only the 256 px tiles from `worldMap_files/` that are on screen, so the 4K map stays smooth at any zoom.

The page also imports `history.js` as a module and logs `newStory` to the console.

## Running it

Serve the repo root over HTTP (`npx serve .` or `python3 -m http.server`) and open the page. Opening the file directly (`file://`) blocks tile loading.

## Desktop app (experimental)

- `package.json` has `"start": "electron ."`, but there is no Electron main-process file yet.
- `src-tauri/src-tauritauri.conf.json` is a Tauri config for a 1280×800 window named WORLDSHAPER. It is in the wrong path (it should be `src-tauri/tauri.conf.json`) and there is no Tauri Rust project yet.

See [[Known Issues]].
