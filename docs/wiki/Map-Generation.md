# Map Generation

Source: `perlin-gen.js`. Despite the name, it uses **simplex** noise (`simplex-noise`'s `createNoise2D`), a faster relative of Perlin noise.

## Settings

```js
const CONFIG = {
  width: 3840,       // output width in px (4K)
  height: 2160,      // output height in px
  scale: 0.004,      // terrain zoom – smaller = bigger continents
  warpScale: 0.002,  // zoom of the domain-warp noise
  warpStrength: 0.2, // how far the warp bends coastlines
  edgeMargin: 0.03,  // fraction of the map that fades to ocean at the edges
};
```

## Pipeline (per pixel)

1. **Domain warp** – two noise samples (`wx`, `wy`, the second offset by 100) shift the sample position so coastlines curve.
2. **Fractal Brownian motion (`fbm`)** – 4 octaves of noise are summed; each octave has double the frequency and half the amplitude of the last. The result is normalised to −1…1, then mapped to 0…1.
3. **Edge mask (`getEdgeMask`)** – a value from 0 to 1 that drops to 0 in the outer 3% of the map, so the world is surrounded by deep water.
4. **Elevation** – `elevation = (noise × mask) ^ 1.1`. The power slightly flattens lowlands.
5. **Colour (`getBiomeColor`)** – the first entry in the preset's colour table whose threshold is above the elevation gives the RGB colour. See [[Planet Presets]].

## Output

`sharp` writes the RGBA buffer twice:

| File | Format |
| --- | --- |
| `worldMap.png` | Full 3840×2160 image |
| `worldMap.dzi` + `worldMap_files/0…12/` | Deep Zoom pyramid, 256 px JPEG tiles, 13 zoom levels, read by the [[Map Viewer]] |

## Tweaking

- Bigger continents: lower `scale` (e.g. `0.002`).
- Wilder coastlines: raise `warpStrength` (e.g. `0.5`).
- More detail: raise the octave count in `fbm` (each extra octave costs about 25% more time).
- Repeatable worlds: `createNoise2D` accepts a random function, e.g. `createNoise2D(seedrandom("my-seed"))`. Preset selection uses `Math.random()` and would need the same change.
