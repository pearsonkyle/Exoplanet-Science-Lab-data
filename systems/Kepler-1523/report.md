# Kepler-1523

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272083995 | 2 | 2 min | 34,598 | 2460507 to 2460559 |
| Kepler | kplr009353742 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1523 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 1421 | folded (SNR 43.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1523 transits folded at one period: T0 2455694.09148 ± 0.00113, P 0.9387531 ± 0.00000253 d, 239 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1523 b subtracted; 34,420 points over 52.6541 d, white noise 19350 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8175318 d | 2945 | 0.829 | 5.646 | 61 | candidate |
| 2.726734 d | 4162 | 1.34 | 5.473 | 18 | candidate |
| 0.5453571 d | 2583 | 0.677 | 5.393 | 88 | candidate |
| 0.734188 d | 4071 | 0.369 | 5.375 | 65 | candidate |
| 4.518386 d | 5261 | 1.46 | 5.373 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1523 b subtracted; 64,587 points over 1459.45 d, white noise 307.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.5074 d | 326.9 | 1.27 | 6.944 | 12 | alias |
| 1.881411 d | 75.62 | 0.381 | 5.165 | 0 |  (0 transits with data) |
| 2.684019 d | 83.25 | 0.434 | 5.16 | 0 |  (0 transits with data) |
| 0.7769212 d | 45.42 | 0.408 | 5.056 | 0 |  (0 transits with data) |
| 0.9533282 d | 45.3 | 0.476 | 4.938 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

