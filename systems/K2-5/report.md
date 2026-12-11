# K2-5

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38064757 | 4 | 30 min, 2 min | 47,245 | 2458544 to 2460285 |
| K2 | ktwo201338508 | 1 | 29 min | 3,317 | 2456810 to 2456890 |

## K2-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| K2 | 12 | not recovered (fold SNR 5.22) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.22; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-5 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| K2 | 6 | not recovered (fold SNR 4.52) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.52; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-5 b, K2-5 c subtracted; 47,079 points over 1741.76 d, white noise 9931 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 5.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.01292 d | 23530 | 0.369 | 9.378 | 1 |  (1 transit with data) |
| 43.21163 d | 23530 | 0.369 | 9.378 | 1 |  (1 transit with data) |
| 52.37765 d | 23560 | 0.369 | 9.376 | 1 |  (1 transit with data) |
| 64.01712 d | 23570 | 0.369 | 9.374 | 1 |  (1 transit with data) |
| 29.29598 d | 23560 | 0.369 | 9.373 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-5 b, K2-5 c subtracted; 3,204 points over 79.7862 d, white noise 1202 ppm; periods 0.5 to 39.893 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.2859 d | 8245 | 1.42 | 10.01 | 0 |  (0 transits with data) |
| 20.0331 d | 8164 | 0.98 | 9.399 | 0 |  (0 transits with data) |
| 2.368353 d | 6049 | 0.0901 | 9.266 | 0 |  (0 transits with data) |
| 17.78256 d | 5904 | 0.94 | 9.235 | 0 |  (0 transits with data) |
| 17.16738 d | 5528 | 0.929 | 9.15 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

