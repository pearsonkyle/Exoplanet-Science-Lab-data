# Kepler-1294

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159721015 | 2 | 2 min | 35,569 | 2460507 to 2460559 |
| Kepler | kplr008429314 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1294 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 18 | 0.33594 +0.01049 −0.01157 | 89.92 +0.05 −0.09 | 0.067 +0.078 −0.045 | 50.61 +1.40 −1.32 | 23.253 +0.674 −0.686 | 112856 +7158 −7637 | ok, 1 window |
| Kepler | 11 | folded (SNR 16.8) | — | 0.03482 +0.00294 −0.00212 | 89.17 +0.05 −0.05 | 0.953 +0.009 −0.009 | 65.89 +3.69 −3.37 | 5.417 +0.209 −0.201 | 1213 +213 −143 | ok, 11 windows |

Kepler: too shallow to time transit by transit; all 11 transits folded at one period: T0 2455774.10943 ± 0.00381, P 115.6853346 ± 0.00123 d, 742 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1294 b folded, TESS](figures/Kepler-1294_b_tess_fold.svg)

![Kepler-1294 b folded, Kepler](figures/Kepler-1294_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1294 b subtracted; 35,380 points over 52.651 d, white noise 49620 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 1.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.21182 d | 42830 | 10.7 | 5.692 | 43 | candidate |
| 1.191932 d | 41390 | 10.7 | 5.664 | 44 | candidate |
| 2.425494 d | 59090 | 5.4 | 4.637 | 22 | alias |
| 19.50563 d | 270700 | 2.33 | 4.486 | 3 | candidate (single event: one transit carries 100% of the SNR²) |
| 2.381861 d | 52000 | 5.38 | 4.278 | 22 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1294 b subtracted; 54,782 points over 1238.54 d, white noise 379.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.162661 d | 43.25 | 7.89 | 12.35 | 986 | threshold |
| 1.208863 d | 41.42 | 5.21 | 9.415 | 943 | threshold |
| 2.325655 d | 58.83 | 4.57 | 9.056 | 492 | alias (secondary eclipse at phase 0.505, 86% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 3.487999 d | 51.95 | 7.4 | 8.34 | 332 | alias |
| 2.417632 d | 37.1 | 7.76 | 7.315 | 476 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

