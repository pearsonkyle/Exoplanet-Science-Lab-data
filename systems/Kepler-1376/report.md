# Kepler-1376

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158386680 | 3 | 2 min | 49,243 | 2460340 to 2460533 |
| Kepler | kplr007019524 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1376 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 256 | folded (SNR 13.4) | — | 0.01002 +0.00045 −0.00042 | 88.93 +0.73 −0.77 | 0.243 +0.167 −0.165 | 12.94 +0.47 −0.48 | 3.044 +0.131 −0.157 | 100 +9 −8 | ok, 249 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 273 transits folded at one period: T0 2455694.54960 ± 0.00234, P 5.3087454 ± 0.0000295 d, 103 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1376 b folded, Kepler](figures/Kepler-1376_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1376 b subtracted; 48,982 points over 193.357 d, white noise 16270 ppm; periods 0.5 to 49.858 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.490671 d | 4123 | 0.509 | 5.735 | 44 | candidate |
| 4.242233 d | 4980 | 0.855 | 5.668 | 18 | candidate |
| 1.67398 d | 2333 | 1.66 | 5.548 | 40 | candidate |
| 3.34791 d | 3645 | 1.33 | 5.491 | 20 | alias |
| 1.590314 d | 3402 | 0.691 | 5.477 | 44 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1376 b subtracted; 64,563 points over 1459.45 d, white noise 253.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.593916 d | 83.85 | 0.363 | 5.688 | 0 |  (0 transits with data) |
| 5.668267 d | 41.27 | 3.16 | 5.558 | 232 | candidate |
| 4.060177 d | 54.9 | 1.11 | 5.2 | 84 | alias |
| 2.561862 d | 42.78 | 1.13 | 5.164 | 150 | candidate |
| 3.298316 d | 33.89 | 2.25 | 5.101 | 408 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

