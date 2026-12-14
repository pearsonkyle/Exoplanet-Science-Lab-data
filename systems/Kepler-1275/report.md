# Kepler-1275

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270521167 | 4 | 2 min | 73,356 | 2460313 to 2460559 |
| Kepler | kplr008757824 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1275 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 366 | folded (SNR 13) | — | 0.00902 +0.00146 −0.00133 | 85.03 +2.73 −1.01 | 0.743 +0.123 −0.402 | 8.46 +0.54 −0.56 | 2.267 +0.826 −0.513 | 81 +28 −22 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 395 transits folded at one period: T0 2455695.67929 ± 0.00177, P 3.6568974 ± 0.0000154 d, 87.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1275 b folded, Kepler](figures/Kepler-1275_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1275 b subtracted; 72,992 points over 246.344 d, white noise 17990 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.527602 d | 4861 | 0.259 | 5.919 | 67 | candidate |
| 1.028393 d | 3371 | 0.318 | 5.476 | 98 | candidate |
| 11.17562 d | 5285 | 1.19 | 5.27 | 10 | alias |
| 2.641529 d | 3237 | 0.799 | 5.207 | 39 | candidate |
| 7.758437 d | 4939 | 1.13 | 5.142 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1275 b subtracted; 64,564 points over 1459.45 d, white noise 219.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.741747 d | 44.41 | 1.65 | 6.027 | 356 | unstable |
| 41.64808 d | 90.91 | 4.34 | 5.813 | 31 | candidate |
| 7.483531 d | 67.68 | 1.26 | 5.731 | 102 | alias |
| 18.70745 d | 54.12 | 4.81 | 5.507 | 71 | candidate |
| 2.541898 d | 58.81 | 0.509 | 5.455 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

