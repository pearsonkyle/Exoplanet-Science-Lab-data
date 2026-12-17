# Kepler-91

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352011875 | 11 | 2 min | 189,231 | 2458683 to 2460559 |
| Kepler | kplr008219268 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-91 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 10) | — | 0.02255 +0.00185 −0.00193 | 69.94 +1.60 −1.46 | 0.871 +0.029 −0.031 | 2.54 +0.13 −0.11 | 10.756 +0.764 −0.836 | 509 +87 −83 | ok, 22 windows |
| Kepler | 217 | folded (SNR 27.4) | — | 0.02073 +0.00068 −0.00057 | 70.17 +1.25 −1.38 | 0.862 +0.017 −0.018 | 2.54 +0.11 −0.11 | 11.014 +0.250 −0.221 | 430 +29 −23 | ok, 214 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459623.20582 ± 0.01, P 6.2466911 ± 0.000116 d, 385 ppm in the fold.

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455687.75810 ± 0.00901, P 6.2466692 ± 0.000133 d, 309 ppm in the fold.

TESS fit: 22 of 44 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-91 b folded, TESS](figures/Kepler-91_b_tess_fold.svg)

![Kepler-91 b folded, Kepler](figures/Kepler-91_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-91 b subtracted; 188,474 points over 1875.85 d, white noise 2975 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.853261 d | 471.2 | 4.26 | 7.923 | 39 | unstable |
| 75.61856 d | 974.2 | 6.89 | 6.648 | 4 | candidate |
| 44.39725 d | 688.5 | 12.6 | 5.779 | 4 | candidate |
| 94.49761 d | 668.6 | 9.07 | 5.236 | 4 | alias |
| 98.63009 d | 535.7 | 17.6 | 5.076 | 3 | alias (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-91 b subtracted; 65,115 points over 1470.42 d, white noise 197.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.12596 d | 48.6 | 7.7 | 5.47 | 431 | residue (inconsistent depths: χ²/dof 1.3) |
| 2.894968 d | 63.88 | 3.81 | 5.407 | 465 | alias |
| 5.418801 d | 69.41 | 5.55 | 5.132 | 253 | unstable |
| 1.447003 d | 34.02 | 5.62 | 4.863 | 935 | alias |
| 0.8333246 d | 29.96 | 3.33 | 4.516 | 1624 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

