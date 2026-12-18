# TOI-1441

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 233951353 | 13 | 2 min | 219,097 | 2458683 to 2460610 |

## TOI-1441 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | folded (SNR 19.4) | — | 0.02000 +0.00050 −0.00052 | 89.39 +0.39 −0.37 | 0.288 +0.152 −0.176 | 26.88 +1.04 −1.51 | 6.127 +0.105 −0.096 | 400 +20 −21 | ok, 17 windows |

TESS: too shallow to time transit by transit; all 21 transits folded at one period: T0 2459645.40407 ± 0.00541, P 22.0929740 ± 0.000215 d, 341 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 229.9 m/s, mass < 3.347 M Jup (95%), e held.

![TOI-1441 b folded, TESS](figures/TOI-1441_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1441 b subtracted; 218,113 points over 1926.95 d, white noise 794.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.74247 d | 277 | 4.78 | 6.122 | 3 | candidate |
| 99.37482 d | 217.5 | 5.67 | 6.053 | 4 | candidate |
| 42.10998 d | 185.1 | 3.79 | 5.742 | 8 | candidate |
| 54.65685 d | 262.9 | 1.89 | 5.511 | 7 | candidate |
| 33.32612 d | 229.4 | 2.08 | 5.35 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

