# NDcalculator

A long-exposure calculator for photographers using ND filters, on digital or film.

**Live:** https://aenme.github.io/NDcalculator/

Pick your metered shutter speed, stack your filters, and get the exposure time to set on the camera.
On film, it also corrects for reciprocity failure, which most ND calculators ignore.

## Features

- **Filter stacking**: ND2 to ND6400, any combination, duplicates included (tap to add, `+`/`−` to stack).
- **Extra stops**: add aperture or ISO changes, or any filter not in the list, in half-stop steps.
- **Film reciprocity correction** for Ilford HP5+, FP4+, Delta 400, Kodak Portra 400 and Ektar 100.
  The result shows the corrected time with the metered time and the added seconds beside it.
- **Field warnings**: past 1 minute, a reminder to use a remote release and bulb mode; past 1 hour, to check battery and tripod.
- **One file, no dependencies**: plain HTML, CSS and JavaScript. No build step, no tracking. Save the page and it works offline.

## How to use

1. Meter the scene **without** the filters and set **Base shutter speed** to that reading.
2. Tap each filter you'll mount. Tap again or use `+` to stack the same strength twice.
3. Optional: enter **Additional stops** if you also changed aperture or ISO.
4. On film, pick your stock under **Film reciprocity failure**.
5. Read **Target exposure** and set it on the camera (bulb mode past 30").

## The math

### Stops and filter factors

Each stop halves the light, so each stop doubles the exposure time.
An ND filter's name is its filter factor: an ND8 passes 1/8 of the light, which is 3 stops (2³ = 8).

```
stops        = sum of all filter stops + additional stops
metered time = base shutter × 2^stops
```

| Filter | Stops | Filter | Stops |
| ------ | ----- | ------ | ----- |
| ND2    | 1     | ND64   | 6     |
| ND4    | 2     | ND400  | 8.6   |
| ND8    | 3     | ND1000 | 10    |
| ND16   | 4     | ND4000 | 12    |
| ND32   | 5     | ND6400 | 12.6  |

Stacking filters adds their stops: ND8 + ND1000 = 13 stops, a factor of ×8192.
The 8.6 and 12.6 values are rounded: log₂(400) = 8.64, log₂(6400) = 12.64.

### Reciprocity failure

The rule "half the light, double the time" holds for digital sensors.
Film loses sensitivity on long exposures: past about one second, a metered 10 s exposure comes out underexposed.
The correction follows a power law:

```
corrected time = metered time ^ p     (applied when metered time ≥ 1 s)
```

| Film              | p    | Source                                    |
| ----------------- | ---- | ----------------------------------------- |
| Ilford HP5+       | 1.31 | Ilford reciprocity formula                |
| Ilford FP4+       | 1.26 | Ilford reciprocity formula                |
| Ilford Delta 400  | 1.41 | Ilford reciprocity formula                |
| Kodak Portra 400  | 1.35 | Approximation (Kodak publishes no formula) |
| Kodak Ektar 100   | 1.40 | Approximation (Kodak publishes no formula) |

Kodak values are starting points: bracket long exposures on these stocks.

### Worked examples

| Base  | Filters        | Stops | Metered | Film       | Set on camera |
| ----- | -------------- | ----- | ------- | ---------- | ------------- |
| 1/100 | ND1000         | 10    | 10.2 s  | Digital    | 10.2 s        |
| 1/100 | ND1000         | 10    | 10.2 s  | HP5+       | 21.1 s        |
| 1/100 | ND1000         | 10    | 10.2 s  | Delta 400  | 26.6 s        |
| 1/250 | ND1000 + ND8   | 13    | 32.8 s  | HP5+       | 1m 37s        |

## Run it locally

Download `index.html` and open it in a browser. That's it.

## Project structure

```
index.html   UI, styles and logic in one file
```

The logic sits at the bottom of the file:
`ND_FILTERS` (filter list), `RECIPROCITY` (one function per film stock) and `recalc()` (all the arithmetic).
To add a film stock, add an `<option>` to the reciprocity `<select>` and a matching entry in `RECIPROCITY`.

## Roadmap

- More film stocks, each with its manufacturer source cited
- Inline explanations of stops and reciprocity in the UI
- Installable offline web app (PWA)
- Tests for the calculation functions

## Contributing

Issues and pull requests welcome, especially reciprocity data for other film stocks with a link to the manufacturer's datasheet.

## License

MIT, see [LICENSE](LICENSE).
