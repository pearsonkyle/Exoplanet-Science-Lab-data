# Kepler-1939

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120578688 | 9 | 30 min, 2 min | 127,153 | 2458683 to 2460533 |

## Kepler-1939 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1939 b subtracted; 126,647 points over 1849.77 d, white noise 4944 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 28.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.71784 d | 144700 | 0.386 | 81.75 | 0 | threshold (0 transits with data) |
| 70.94652 d | 144500 | 0.617 | 81.74 | 0 | alias (0 transits with data) |
| 86.60155 d | 145200 | 0.779 | 81.73 | 0 | alias (0 transits with data) |
| 88.47639 d | 88230 | 0.27 | 64.83 | 1 | alias (1 transit with data) |
| 89.59726 d | 87230 | 0.27 | 64.47 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)
