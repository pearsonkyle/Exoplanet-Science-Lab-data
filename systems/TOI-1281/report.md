# TOI-1281

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232971294 | 9 | 2 min | 153,362 | 2458683 to 2460367 |

## TOI-1281 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | folded (SNR 17.8) | — | 0.01798 +0.00053 −0.00049 | 89.14 +0.61 −0.86 | 0.168 +0.156 −0.119 | 11.21 +0.28 −0.39 | 4.355 +0.081 −0.075 | 323 +19 −18 | ok, 35 windows |

TESS: too shallow to time transit by transit; all 42 transits folded at one period: T0 2459526.88157 ± 0.00392, P 6.3909784 ± 0.0000516 d, 280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 403.2 m/s, mass < 4.189 M Jup (95%), e held.

![TOI-1281 b folded, TESS](figures/TOI-1281_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1281 b subtracted; 152,784 points over 1684.09 d, white noise 851.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.28298 d | 185.4 | 3.04 | 7.102 | 18 | alias |
| 79.69505 d | 261.7 | 5.87 | 6.953 | 4 | candidate |
| 55.17505 d | 336 | 6.38 | 6.713 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 50.12364 d | 298 | 5.41 | 6.496 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 12.08949 d | 118.6 | 5.58 | 6.336 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

