# CoRoT-26

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 322388624 | 1 | 2 min | 11,954 | 2460480 to 2460506 |

## CoRoT-26 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-26 b subtracted; 11,864 points over 26.4056 d, white noise 51450 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.366488 d | 22690 | 0.804 | 5.068 | 7 | candidate |
| 2.735146 d | 20500 | 1.11 | 4.923 | 6 | candidate |
| 0.7430286 d | 10650 | 1.08 | 4.736 | 21 | candidate |
| 1.398493 d | 15950 | 0.829 | 4.721 | 12 | alias |
| 1.200853 d | 18320 | 0.51 | 4.603 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

