# Kepler-1739

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272279981 | 3 | 2 min | 55,097 | 2459420 to 2459824 |
| Kepler | kplr010482160 | 17 | 29 min, 59 s | 313,226 | 2454965 to 2456424 |

## Kepler-1739 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | part by part | — | 0.09071 +0.00378 −0.00673 | 87.07 +0.21 −0.21 | 0.900 +0.022 −0.028 | 17.56 +0.93 −0.93 | 1.934 +0.149 −0.121 | 8229 +701 −1176 | ok, 11 windows |
| Kepler | 135 | folded (SNR 30.1) | — | 0.02832 +0.00179 −0.00150 | 86.91 +0.16 −0.19 | 0.941 +0.008 −0.010 | 17.41 +0.87 −0.84 | 1.344 +0.055 −0.052 | 802 +105 −83 | ok, 25 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459435.14360 ± null, P 7.2338066 ± 0.0233 d, 2660 ppm in the fold.

Kepler: too shallow to time transit by transit; all 150 transits folded at one period: T0 2455697.32861 ± 0.000994, P 7.3437336 ± 0.0000173 d, 509 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1739 b folded, TESS](figures/Kepler-1739_b_tess_fold.svg)

![Kepler-1739 b folded, Kepler](figures/Kepler-1739_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1739 b subtracted; 54,501 points over 403.615 d, white noise 20320 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.200182 d | 7368 | 0.419 | 5.768 | 23 | candidate |
| 0.6623397 d | 4583 | 0.203 | 5.56 | 115 | candidate |
| 0.8815712 d | 7707 | 0.0928 | 5.469 | 66 | candidate |
| 3.904108 d | 6453 | 0.571 | 5.334 | 19 | candidate |
| 1.422231 d | 3299 | 0.74 | 5.15 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1739 b subtracted; 312,470 points over 1459.45 d, white noise 274.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.24655 d | 239.4 | 2.41 | 5.59 | 10 | alias |
| 1.919592 d | 75.28 | 0.452 | 5.533 | 99 | alias |
| 10.15855 d | 93.82 | 1.47 | 5.394 | 97 | alias |
| 2.873375 d | 67.68 | 0.786 | 5.325 | 67 | alias |
| 4.16542 d | 69.51 | 0.779 | 4.569 | 45 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

