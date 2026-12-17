# Kepler-918

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28450124 | 3 | 2 min | 54,491 | 2460368 to 2460584 |
| Kepler | kplr010879038 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-918 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 220 | folded (SNR 13.2) | — | 0.01281 +0.00044 −0.00049 | 89.18 +0.57 −0.70 | 0.183 +0.148 −0.127 | 12.81 +0.47 −0.50 | 2.858 +0.102 −0.087 | 164 +12 −12 | ok, 212 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 239 transits folded at one period: T0 2455696.17873 ± 0.00225, P 4.8538283 ± 0.0000259 d, 169 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-918 b folded, Kepler](figures/Kepler-918_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-918 b subtracted; 54,248 points over 216.641 d, white noise 28650 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.681079 d | 7353 | 0.785 | 6.693 | 45 | candidate |
| 0.504666 d | 3213 | 1.26 | 6.647 | 150 | candidate |
| 0.840511 d | 4416 | 1.04 | 6.549 | 91 | alias |
| 0.6729931 d | 3266 | 1.4 | 6.135 | 114 | alias |
| 1.008993 d | 4049 | 1.29 | 5.961 | 74 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-918 b subtracted; 51,569 points over 1459.45 d, white noise 385.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.439257 d | 84.39 | 3.5 | 6.091 | 139 | candidate |
| 11.69403 d | 158.9 | 1.13 | 5.322 | 26 | candidate |
| 21.87944 d | 212.7 | 1.15 | 5.125 | 17 | candidate |
| 19.70413 d | 237.4 | 0.718 | 4.696 | 0 |  (0 transits with data) |
| 9.32327 d | 123.3 | 1.05 | 4.397 | 16 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

