# K2-202

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo216405287 | 1 | 29 min | 3,295 | 2457302 to 2457383 |

## K2-202 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 22 | folded (SNR 9.08) | — | — | — | — | — | — | — | no windows, 0 windows |

K2: too shallow to time transit by transit; all 24 transits folded at one period: T0 2457341.70683 ± 0.00152, P 3.4046987 ± 0.000221 d, 500 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-202 b subtracted; 3,156 points over 81.2366 d, white noise 152.2 ppm; periods 0.5 to 40.618 d; the periodogram's noise floor is SNR 8.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.10114 d | 8940 | 3.96 | 47.09 | 1 | alias (1 transit with data) |
| 29.3562 d | 10080 | 2.33 | 43.51 | 1 | alias (1 transit with data; odd/even depths differ by 29.0σ (481 and 10290 ppm): an eclipsing binary at 58.7124 d?) |
| 21.06056 d | 10550 | 1.15 | 43.25 | 1 | alias (1 transit with data) |
| 27.93486 d | 9767 | 1.49 | 41.07 | 1 | alias (1 transit with data) |
| 28.42417 d | 9874 | 1.51 | 41.02 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

