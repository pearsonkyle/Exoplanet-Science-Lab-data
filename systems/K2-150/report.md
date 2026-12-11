# K2-150

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376879419 | 3 | 2 min | 41,317 | 2459448 to 2460233 |
| K2 | ktwo220598331 | 1 | 29 min | 3,248 | 2457393 to 2457471 |

## K2-150 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| K2 | 7 | not recovered (fold SNR 5.72) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.72; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-150 b subtracted; 41,162 points over 784.995 d, white noise 10470 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.24193 d | 8938 | 0.947 | 6.75 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 11.24888 d | 9743 | 0.451 | 6.692 | 5 | unstable |
| 8.884617 d | 5231 | 1.25 | 6.456 | 6 | alias |
| 9.638655 d | 7695 | 0.547 | 6.33 | 6 | unstable |
| 27.12648 d | 8125 | 0.954 | 6.154 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-150 b subtracted; 3,128 points over 78.0697 d, white noise 514.6 ppm; periods 0.5 to 39.035 d; the periodogram's noise floor is SNR 4.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.614001 d | 45180 | 0.18 | 16.43 | 0 | alias (0 transits with data) |
| 1.941158 d | 169900 | 0.268 | 16.16 | 0 | alias (0 transits with data) |
| 5.863885 d | 120400 | 0.463 | 16.1 | 0 | alias (0 transits with data) |
| 2.574307 d | 113100 | 0.353 | 16.09 | 0 | alias (0 transits with data) |
| 2.186134 d | 2071000 | 0.362 | 16.06 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

