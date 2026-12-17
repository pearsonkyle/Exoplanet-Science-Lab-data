# Kepler-599

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120686620 | 6 | 2 min | 105,034 | 2459391 to 2460533 |
| Kepler | kplr005774349 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-599 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 45.3) | — | 0.02636 +0.00033 −0.00041 | 89.84 +0.11 −0.14 | 0.090 +0.076 −0.062 | 32.06 +0.36 −0.44 | 3.808 +0.039 −0.038 | 695 +18 −22 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 75 transits folded at one period: T0 2455676.97625 ± 0.00329, P 15.6556614 ± 0.000125 d, 743 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-599 b folded, Kepler](figures/Kepler-599_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-599 b subtracted; 104,620 points over 1142.48 d, white noise 18360 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7767046 d | 1325 | 1.67 | 5.73 | 192 | candidate |
| 1.941522 d | 1842 | 2.07 | 5.607 | 76 | alias |
| 5.382769 d | 5461 | 0.679 | 5.507 | 25 | candidate |
| 4.649703 d | 1853 | 4.62 | 5.461 | 31 | candidate |
| 2.867903 d | 4713 | 0.447 | 5.332 | 47 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-599 b subtracted; 50,003 points over 1426.41 d, white noise 332.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.281427 d | 200.8 | 0.218 | 6.273 | 0 |  (0 transits with data) |
| 8.166716 d | 139.4 | 0.857 | 5.567 | 0 |  (0 transits with data) |
| 12.89789 d | 99.81 | 2.39 | 5.133 | 78 | candidate |
| 1.771239 d | 71.67 | 0.594 | 5.029 | 0 |  (0 transits with data) |
| 7.901632 d | 94.38 | 1.52 | 5.02 | 125 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

