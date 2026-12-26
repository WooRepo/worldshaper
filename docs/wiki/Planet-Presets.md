# Planet Presets

`perlin-gen.js` picks one preset at random each run and logs it as `Generating planet preset: <name>`.

Each preset is a table of `[threshold, [R, G, B]]`. A pixel takes the colour of the first row whose threshold is above its elevation (0 = deepest, 1 = highest).

## standard – Earth-like

| Elevation below | Biome | RGB |
| --- | --- | --- |
| 0.35 | Deep ocean | 20, 50, 120 |
| 0.40 | Shallow water | 40, 90, 180 |
| 0.46 | Beach | 210, 200, 130 |
| 0.60 | Grassland | 60, 140, 50 |
| 0.70 | Forest | 30, 90, 30 |
| 0.82 | Mountain | 100, 90, 80 |
| above | Snow | 240, 240, 250 |

## desert – no water

| Elevation below | RGB |
| --- | --- |
| 0.25 | 222, 212, 144 |
| 0.30 | 207, 196, 126 |
| 0.46 | 210, 200, 130 |
| above | 176, 158, 91 |

## fireLand

Same as **standard**, but grassland is orange (199, 140, 74) and forest is red (199, 74, 76).

## purplePalace

Same as **standard**, but grassland is magenta (182, 50, 194) and forest is violet (109, 31, 145).

## random

Every colour and the sea level are rolled:

- Sea level: 0.32–0.48.
- Water, shore, land and mountain colours are random within set ranges.
- Mountains are the land colour × 0.6; peaks are the land colour + 100.

## Adding a preset

1. Add the name to `PLANETS`.
2. Add an `else if (selectedPlanet === "yourName")` branch that sets `colours`.
3. Keep thresholds ascending and end with `Infinity`.
