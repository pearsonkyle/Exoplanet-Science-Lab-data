# POTS-1

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 341694238 | 3 | 2 min | 52,415 | 2458599 to 2460097 |

## POTS-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 1.05) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.05; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** POTS-1 b subtracted; 46,439 points over 1497.14 d, white noise 599700 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 5.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.236739 d | 264300 | 0.687 | 4.564 | 8 | candidate |
| 1.130172 d | 201700 | 0.132 | 4.314 | 56 | candidate |
| 1.975795 d | 161200 | 0.296 | 4.087 | 37 | unstable |
| 1.738106 d | 141300 | 0.339 | 4.069 | 43 | unstable |
| 11.16936 d | 274700 | 0.676 | 3.812 | 5 |  |

![Periodogram, TESS](figures/residual_tess.svg)

