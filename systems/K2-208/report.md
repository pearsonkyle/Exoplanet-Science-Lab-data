# K2-208

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399722652 | 6 | 30 min, 2 min | 88,779 | 2458386 to 2460988 |
| K2 | ktwo220225178 | 1 | 29 min | 3,135 | 2457393 to 2457471 |

## K2-208 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| K2 | 18 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-208 b subtracted; 88,423 points over 2602.27 d, white noise 2874 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.51177 d | 3475 | 2.6 | 9.427 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 81.62811 d | 3476 | 2.6 | 9.427 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 38.66595 d | 3472 | 2.6 | 9.427 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 66.78664 d | 3471 | 2.6 | 9.427 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 63.41108 d | 3117 | 1.86 | 8.651 | 2 | alias (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-208 b subtracted; 2,991 points over 78.0697 d, white noise 177.5 ppm; periods 0.5 to 39.035 d; the periodogram's noise floor is SNR 6.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.80524 d | 2888 | 1.42 | 17.54 | 1 |  (1 transit with data) |
| 11.50789 d | 3369 | 0.937 | 17.49 | 0 |  (0 transits with data) |
| 7.673884 d | 1881 | 0.752 | 16.54 | 0 |  (0 transits with data) |
| 19.58123 d | 4425 | 1.69 | 16.14 | 1 | threshold (1 transit with data) |
| 13.72485 d | 5858 | 1.17 | 14.88 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

