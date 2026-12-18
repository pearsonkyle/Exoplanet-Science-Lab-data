# Kepler-1942

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271350547 | 5 | 2 min | 94,145 | 2459391 to 2460559 |

## Kepler-1942 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1942 b subtracted; 93,770 points over 1168.55 d, white noise 18650 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5988932 d | 1314 | 2.25 | 6.75 | 219 | candidate |
| 1.197767 d | 1934 | 1.63 | 6.02 | 111 | alias |
| 6.277976 d | 3708 | 2.36 | 5.935 | 20 | candidate |
| 0.8983248 d | 1341 | 2.14 | 5.456 | 147 | alias |
| 1.496793 d | 1526 | 2.54 | 5.303 | 87 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

