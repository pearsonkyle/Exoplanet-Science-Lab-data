# CoRoT-23

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 108155949 | 1 | 2 min | 11,878 | 2460480 to 2460506 |

## CoRoT-23 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-23 b subtracted; 11,788 points over 26.4056 d, white noise 34820 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9103726 d | 14110 | 0.411 | 5.192 | 17 | alias |
| 0.5047217 d | 12330 | 0.268 | 5.023 | 32 | candidate |
| 0.518847 d | 6526 | 0.934 | 5.007 | 33 | candidate |
| 1.663736 d | 10830 | 1.03 | 4.822 | 10 | candidate |
| 1.134903 d | 9432 | 1.17 | 4.718 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

