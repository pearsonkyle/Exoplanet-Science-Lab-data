# Kepler-921

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48448706 | 3 | 2 min | 46,349 | 2460480 to 2460559 |

## Kepler-921 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.43) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.43; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-921 b subtracted; 46,067 points over 79.3178 d, white noise 15860 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.899796 d | 4253 | 0.447 | 5.183 | 36 | candidate |
| 8.241904 d | 6037 | 0.858 | 5.075 | 9 | alias |
| 2.668141 d | 3625 | 0.856 | 5.042 | 25 | candidate |
| 20.46884 d | 5262 | 2.55 | 5.036 | 4 | alias |
| 1.229725 d | 2794 | 0.691 | 5.031 | 51 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

