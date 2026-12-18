# TOI-1054

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366989877 | 6 | 2 min | 96,632 | 2458654 to 2461233 |

## TOI-1054.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 3.78 | 0.02357 +0.00049 −0.00046 | 89.33 +0.44 −0.43 | 0.270 +0.150 −0.176 | 23.11 +0.80 −1.26 | 5.052 +0.054 −0.045 | 555 +23 −22 | ok, 6 windows |

**All missions on one line:** 6 times over 7.0 yr; T0 2459734.997153 ± 0.001250, P 15.50759705 ± 1.8e-5 d; χ²ᵣ 1.395, scatter 3.736 min (median error 3.78 min). No flag.

![O − C of TOI-1054.01](figures/TOI-1054.01_oc.svg)

**Transits and velocities in one fit** (115 velocities: HARPS post-2015, 99; HARPS15 · DRS 3.3.6, 16; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 7.564 m/s, mass < 0.1003 M Jup (95%), e 0.118 +0.152 −0.083 (consistent with zero: under 0.395 at 95%).

![TOI-1054.01 folded, TESS](figures/TOI-1054.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1054.01 subtracted; 96,202 points over 2578.87 d, white noise 475.3 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.6759 d | 270.1 | 1.95 | 6.327 | 3 | candidate |
| 30.98117 d | 180.7 | 2.51 | 6.101 | 6 | alias |
| 30.51674 d | 237.7 | 2.51 | 6.035 | 3 | candidate |
| 50.46528 d | 199.7 | 2.13 | 6.032 | 5 | alias |
| 12.01019 d | 169 | 0.989 | 5.514 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

