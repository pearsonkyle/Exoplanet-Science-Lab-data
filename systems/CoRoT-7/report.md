# CoRoT-7

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 280304863 | 3 | 2 min | 46,145 | 2458468 to 2460689 |

## CoRoT-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 75 | not recovered (fold SNR 6.29) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.29; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-7 b subtracted; 45,970 points over 2220.61 d, white noise 1808 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.54367 d | 1118 | 1.44 | 6.931 | 4 | candidate |
| 42.29551 d | 933.8 | 2.37 | 6.664 | 3 | untested |
| 1.781079 d | 656.4 | 0.451 | 6.629 | 36 | candidate |
| 0.7935663 d | 216.1 | 1.36 | 5.856 | 81 | unstable |
| 7.201169 d | 457.6 | 2.07 | 5.832 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

