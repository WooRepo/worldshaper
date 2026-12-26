# Voronoi Effect

Source: `voronoi.js`. An experimental animation that "shatters" a map image into Voronoi cells and slides each cell in its own direction. Sample frames are in `result/voronoi0.png` … `voronoi49.png`.

## Steps

1. Loads `continent_map.png` and resizes it to 640×360.
2. Picks 20 random seed points.
3. **`cpic` GPU kernel** – for every pixel, finds the nearest seed point (the Voronoi cell index).
4. **`voronization` GPU kernel** – shifts each pixel by `offset` pixels in a direction based on its cell index (`sin`/`cos` of the index around a circle), wrapping around the image.
5. Renders 50 frames with `offset` = 0…49 and saves each to `result/voronoiN.png` with `sharp`.

## Running

```bash
node voronoi.js
```

Needs `gpu.js` (uses the GPU through headless GL when available, otherwise the CPU).

## Caveats

- `continent_map.png` is not in the repo. Point it at `worldMap.png` to use the generated map.
- `Math.floor(points/2)` is `NaN` (it divides the array, not its length). It should be `points.length / 2`, otherwise every cell gets the same direction.
- `index` is declared `const` and then modified in the kernel.
