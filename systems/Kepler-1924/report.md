# Kepler-1924

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270705258 | 2 | 2 min | 36,370 | 2460507 to 2460559 |
| Kepler | kplr007288444 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1924 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 10.3) | — | 0.01308 +0.00069 −0.00068 | 86.66 +0.37 −0.38 | 0.793 +0.035 −0.047 | 13.54 +0.93 −0.84 | 5.460 +0.233 −0.220 | 171 +19 −17 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455696.11498 ± 0.00556, P 15.3317735 ± 0.000202 d, 132 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1924 b folded, Kepler](figures/Kepler-1924_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1924 b subtracted; 36,208 points over 52.6538 d, white noise 25840 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.873955 d | 8617 | 0.312 | 6.288 | 55 | candidate |
| 7.937268 d | 10680 | 1.08 | 5.167 | 7 | candidate |
| 1.747317 d | 7821 | 0.526 | 5.092 | 26 | alias |
| 2.091029 d | 5453 | 1.18 | 4.99 | 23 | candidate |
| 2.04569 d | 6133 | 0.873 | 4.856 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1924 b subtracted; 64,566 points over 1459.45 d, white noise 353.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.54176 d | 98.94 | 1.9 | 5.314 | 118 | alias |
| 1.145599 d | 60.19 | 0.519 | 5.26 | 0 |  (0 transits with data) |
| 3.85437 d | 59.48 | 1.77 | 5.249 | 342 | alias |
| 5.549634 d | 70.21 | 1.62 | 4.933 | 234 | candidate |
| 2.774816 d | 49.4 | 1.63 | 4.925 | 472 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

