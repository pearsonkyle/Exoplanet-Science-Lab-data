# K2-203

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 333605244 | 6 | 30 min, 2 min | 86,612 | 2458386 to 2460988 |
| K2 | ktwo220170303 | 1 | 29 min | 3,132 | 2457393 to 2457471 |

## K2-203 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 1.72) | — | — | — | — | — | — | — | not run |
| K2 | 7 | not recovered (fold SNR 4.38) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.72; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.38; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-203 b subtracted; 86,238 points over 2602.27 d, white noise 2451 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.06329 d | 1648 | 2.57 | 7.04 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 87.04247 d | 1868 | 1.84 | 6.902 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 77.8801 d | 1868 | 1.84 | 6.902 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 70.46295 d | 1868 | 1.84 | 6.902 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 82.20678 d | 1868 | 1.84 | 6.902 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-203 b subtracted; 2,977 points over 77.9674 d, white noise 140.8 ppm; periods 0.5 to 38.984 d; the periodogram's noise floor is SNR 10.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.52482 d | 6190 | 1.33 | 44.88 | 1 | alias (1 transit with data) |
| 21.27595 d | 5952 | 1.87 | 42.67 | 1 | alias (1 transit with data) |
| 20.29582 d | 5903 | 1.99 | 42.27 | 1 | threshold (1 transit with data) |
| 37.85454 d | 5854 | 2.09 | 41.88 | 1 | alias (1 transit with data) |
| 27.57878 d | 5908 | 2.21 | 41.13 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

