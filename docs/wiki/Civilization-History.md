# Civilization History

Source: `history.js`. Every time it is loaded (by Node or by the browser) it rolls a new civilization, exports it as `newStory`, and prints it with `newStory.tellHistory(...)`.

## Generated names

Names are random consonant/vowel patterns, capitalised:

| Name | Pattern | Example | Used as |
| --- | --- | --- | --- |
| Area name | CVCCVCVVCV | `Mobsixaula` | Region/planet names, plus `-berg`, `-ton` variants |
| Species name | CVCCVC | `Dartek` | Species, `-land`, `-ville`, "republic of …" |
| Leader name | CVCCVC | `Hinvop` | Kings, conquerors, advisors |
| Language | species + "ish" | `Dartekish` | Language |

## Stats

| Stat | Range / options |
| --- | --- |
| Year founded | 0–9,999 |
| Aggression | low, medium, high |
| Diet | herbivore, carnivore, omnivore |
| Habitat | 20 options (forest, desert, ocean, caves, volcanoes, glaciers, …) |
| Lifespan | 0–199 |
| Size | 0–99 |
| Weight | 0–999 |
| Speed | 0–99 |
| Intelligence | 0–249 |
| Population | 0–999,999 |
| Political system | democracy, monarchy, dictatorship, republic |
| Ruler description | ~45 adjectives (wise, despotic, divine, …) |

## Most recent advancement

`advancementPoint` is rolled from 0–4 and picks the era:

| Roll | Era | Pool size | Examples |
| --- | --- | --- | --- |
| 0 | Ancient | 34 | alphabet, bronze working, wheel |
| 1 | Renaissance | 18 | printing press, humanism, cartography |
| 2 | Modern | 52 | steam engine, computers, rocketry |
| 3 | Future | 13 | warp drive, terraforming, wormholes |
| 4 | Ancient (fallback) | – | – |

## Story events

Two events are printed after the stats:

1. **Early history** – one of 3 event types, each with 5 variants (15 total). Types: the first civilization and its fall, the first democracy, and the first major war.
2. **Recent history** – one of 3 event types, each with 5 variants (15 total), e.g. a young conqueror from an unknown region who takes over nearby planets.

Names, years, the political system and the ruler description are inserted into each template, so 30 templates produce many distinct stories.

## Output

```
Name: Dartek
 Year: 4821
 Aggression: high
 Diet: omnivore
 Habitat: caves
 ...
 Most Recent Advancement: printing press
 Ruler Description: enlightened
<early history paragraph>
<recent history paragraph>
advancement point: 1
```

## Adding content

- New option for a stat: add a string to its array (`habitatArray`, `dietArray`, …).
- New event variant: add a string to one of `earlyHistoryArrayEvent1–3` or `recentHistoryArrayEvent1–3`.
- New stat: add the variable, a constructor parameter and field in `class history`, a line in `tellHistory`, and the argument in both the `new history(...)` and `tellHistory(...)` calls.
