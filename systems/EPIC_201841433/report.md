# EPIC 201841433

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 380583651 | 3 | 2 min | 47,958 | 2459527 to 2460286 |
| K2 | ktwo201841433 | 1 | 29 min | 3,420 | 2456810 to 2456890 |

## EPIC 201841433 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| K2 | 18 | not recovered (fold SNR 6.23) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.23; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201841433 b subtracted; 47,801 points over 759.03 d, white noise 15830 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.864708 d | 8145 | 0.566 | 6.29 | 12 | candidate |
| 2.512545 d | 5025 | 0.514 | 5.601 | 27 | candidate |
| 1.296453 d | 4636 | 0.31 | 5.437 | 49 | candidate |
| 2.191166 d | 3711 | 0.746 | 5.328 | 31 | candidate |
| 0.5332733 d | 3289 | 0.231 | 5.314 | 124 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201841433 b subtracted; 3,349 points over 79.9293 d, white noise 351.7 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.36. Listed: 37.59126 d (859.7 ppm, SNR 9.252, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.920478 d | 31740 | 0.32 | 9.915 | 0 | alias (0 transits with data) |
| 1.184937 d | 26630 | 0.326 | 9.915 | 0 |  (0 transits with data) |
| 3.228206 d | 84670 | 0.38 | 9.865 | 0 | alias (0 transits with data) |
| 1.981752 d | 88490 | 0.294 | 9.864 | 0 |  (0 transits with data) |
| 2.002262 d | 129900 | 0.388 | 9.864 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

