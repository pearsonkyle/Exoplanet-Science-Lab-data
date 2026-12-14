# Kepler-1322

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009092504 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1322 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1358 | folded (SNR 27.4) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1449 transits folded at one period: T0 2455713.26982 ± 0.00141, P 0.9628702 ± 0.00000331 d, 248 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Kepler-1322 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 200 | folded (SNR 14.3) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 218 transits folded at one period: T0 2455711.87090 ± 0.00151, P 6.4600526 ± 0.0000238 d, 328 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1322 b, Kepler-1322 c subtracted; 62,977 points over 1421.2 d, white noise 519.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.73882 d | 243.3 | 1.68 | 5.635 | 55 | candidate |
| 0.7002663 d | 77.13 | 0.414 | 5.048 | 0 |  (0 transits with data) |
| 0.618891 d | 76.59 | 0.354 | 4.921 | 0 |  (0 transits with data) |
| 3.24661 d | 78.07 | 1.61 | 4.697 | 395 | alias |
| 1.510133 d | 64.64 | 1.02 | 4.511 | 74 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

