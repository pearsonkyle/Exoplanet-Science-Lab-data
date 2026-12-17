# Kepler-646

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159441621 | 10 | 30 min, 2 min | 147,646 | 2458683 to 2460559 |
| Kepler | kplr008361905 | 10 | 29 min, 59 s | 122,170 | 2455003 to 2456391 |

## Kepler-646 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.42) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 32.1) | — | 0.01819 +0.00049 −0.00050 | 89.28 +0.28 −0.20 | 0.392 +0.089 −0.145 | 31.47 +1.30 −1.25 | 3.611 +0.111 −0.070 | 331 +18 −18 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455697.96919 ± 0.00306, P 15.8735296 ± 0.000121 d, 345 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-646 b folded, Kepler](figures/Kepler-646_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-646 b subtracted; 147,026 points over 1875.84 d, white noise 8601 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.50519 d | 4256 | 2.32 | 6.714 | 4 | candidate |
| 66.93539 d | 2132 | 6.33 | 6.525 | 5 | candidate |
| 71.66441 d | 7128 | 1.24 | 6.48 | 2 | alias |
| 10.17961 d | 1743 | 2.16 | 6.199 | 22 | candidate |
| 65.52219 d | 6398 | 1.95 | 6.108 | 2 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-646 b subtracted; 121,779 points over 1388.15 d, white noise 165.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.99015 d | 123.6 | 1.81 | 4.888 | 13 | alias |
| 6.170617 d | 56.98 | 1.12 | 4.765 | 64 | alias |
| 85.72799 d | 131.7 | 2.48 | 4.739 | 8 | alias |
| 15.43601 d | 85.64 | 1.15 | 4.619 | 17 | alias |
| 4.363117 d | 59 | 0.643 | 4.442 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

