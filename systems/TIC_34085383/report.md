# TIC 34085383

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 34085383 | 2 | 30 min, 10 min | 4,367 | 2458438 to 2459170 |

## TIC 34085383 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | folded (SNR 21.3) | — | 0.04338 +0.00122 −0.00117 | 89.27 +0.52 −0.64 | 0.138 +0.119 −0.097 | 10.94 +0.38 −0.35 | 2.500 +0.075 −0.081 | 1882 +107 −101 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 15 transits folded at one period: T0 2458803.04229 ± 0.00222, P 3.4779174 ± 0.0000366 d, 1970 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 1187 m/s, mass < 6.974 M Jup (95%), e held.

![TIC 34085383 b folded, TESS](figures/TIC_34085383_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 34085383 b subtracted; 4,356 points over 731.826 d, white noise 838.3 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.167348 d | 458.5 | 0.946 | 5.467 | 18 | alias |
| 2.904036 d | 594.1 | 1.27 | 5.445 | 12 | candidate |
| 3.006808 d | 876.4 | 0.64 | 5.406 | 7 | alias |
| 0.6222258 d | 579.7 | 0.297 | 5.349 | 0 |  (0 transits with data) |
| 3.637817 d | 374.2 | 3.64 | 5.341 | 13 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

