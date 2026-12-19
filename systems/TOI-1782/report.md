# TOI-1782

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 160045097 | 12 | 2 min, 30 min | 186,232 | 2458683 to 2460367 |

## TOI-1782.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | folded (SNR 20.7) | — | 0.03042 +0.00094 −0.00089 | 89.18 +0.58 −0.58 | 0.242 +0.155 −0.169 | 16.90 +0.63 −0.77 | 2.240 +0.064 −0.056 | 926 +58 −54 | ok, 61 windows |

TESS: too shallow to time transit by transit; all 71 transits folded at one period: T0 2459526.00803 ± 0.00186, P 4.9876814 ± 0.0000191 d, 918 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.399 +0.367 −0.362 g/cm³, every a/R★ from it): Rp/R★ 0.02941 +0.00105 −0.00110, i 89.46 +0.38 −0.49°, b 0.154 +0.138 −0.110, a/R★ 16.47 +0.57 −0.61.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 997.1 m/s, mass < 6.362 M Jup (95%), e held.

![TOI-1782.01 folded, TESS](figures/TOI-1782.01_tess_fold.svg)

## TOI-1782.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 155 | folded (SNR 19.8) | — | 0.02407 +0.00076 −0.00077 | 87.88 +1.12 −0.98 | 0.327 +0.127 −0.166 | 8.82 +0.38 −0.46 | 1.537 +0.029 −0.031 | 579 +37 −36 | ok, 156 windows |

TESS: too shallow to time transit by transit; all 180 transits folded at one period: T0 2459524.90430 ± 0.00134, P 1.8290220 ± 0.00000504 d, 610 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.399 +0.367 −0.362 g/cm³, every a/R★ from it): Rp/R★ 0.02329 +0.00140 −0.00123, i 88.02 +1.21 −1.19°, b 0.294 +0.167 −0.181, a/R★ 8.44 +0.29 −0.31.

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 462.1 m/s, mass < 2.265 M Jup (95%), e held.

![TOI-1782.02 folded, TESS](figures/TOI-1782.02_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1782.01, TOI-1782.02, TOI-1782.03 subtracted; 185,630 points over 1684.09 d, white noise 1950 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.14224 d | 1482 | 5.44 | 9.846 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 68.46039 d | 978.1 | 4.22 | 7.923 | 4 | candidate |
| 51.30466 d | 642.1 | 7.02 | 7.757 | 4 | candidate |
| 78.74674 d | 1487 | 3.58 | 7.506 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 86.94705 d | 1318 | 2.35 | 7.029 | 3 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

