# EPIC 220492298

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257802602 | 2 | 2 min | 26,992 | 2459448 to 2459498 |
| K2 | ktwo220492298 | 1 | 29 min | 3,433 | 2457392 to 2457471 |

## EPIC 220492298 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| K2 | 98 | not recovered (fold SNR 7) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 7; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 220492298 b subtracted; 26,891 points over 50.6006 d, white noise 8105 ppm; periods 0.5 to 25.3 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.882163 d | 2493 | 1.21 | 5.261 | 10 | candidate |
| 3.331724 d | 1976 | 1.62 | 4.894 | 10 | candidate |
| 4.169885 d | 3366 | 0.661 | 4.889 | 9 | alias |
| 2.809703 d | 1662 | 1.68 | 4.881 | 14 | candidate |
| 0.5523954 d | 1383 | 0.497 | 4.801 | 67 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 220492298 b subtracted; 3,372 points over 78.3965 d, white noise 198.5 ppm; periods 0.5 to 39.198 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.79864 d | 1826 | 0.822 | 15.35 | 0 | threshold (0 transits with data) |
| 13.73056 d | 3800 | 0.888 | 14.69 | 0 | threshold (0 transits with data) |
| 14.48063 d | 1658 | 0.851 | 14.22 | 0 | threshold (0 transits with data) |
| 20.6056 d | 1401 | 0.958 | 13.58 | 0 | threshold (0 transits with data) |
| 18.38222 d | 1430 | 1 | 13.56 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

