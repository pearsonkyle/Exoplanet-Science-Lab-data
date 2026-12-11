# KOI-2513

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270618386 | 1 | 2 min | 17,066 | 2460507 to 2460533 |
| Kepler | kplr009653622 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## KOI-2513.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 19.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455699.36376 ± 0.00117, P 19.0055620 ± 0.0000527 d, 453 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-2513.01 subtracted; 16,963 points over 26.5848 d, white noise 22490 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.449888 d | 7475 | 0.923 | 4.689 | 9 | candidate |
| 3.107373 d | 7075 | 1.1 | 4.58 | 8 | candidate |
| 4.143453 d | 8920 | 1.07 | 4.5 | 5 | unstable |
| 0.5558624 d | 4655 | 0.476 | 4.447 | 42 | candidate |
| 1.300247 d | 6589 | 0.527 | 4.306 | 17 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-2513.01 subtracted; 64,570 points over 1459.45 d, white noise 292.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.570759 d | 67.23 | 0.86 | 5.21 | 0 |  (0 transits with data) |
| 11.83325 d | 91.34 | 1.51 | 5.101 | 109 | unstable |
| 4.527845 d | 68.06 | 1.01 | 5.012 | 16 | unstable |
| 0.679191 d | 39.58 | 0.434 | 4.977 | 0 |  (0 transits with data) |
| 4.233222 d | 39.63 | 2.64 | 4.96 | 321 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

