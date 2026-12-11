# K2-130

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo217941732 | 1 | 29 min | 3,220 | 2457302 to 2457383 |

## K2-130 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 28 | folded (SNR 11.8) | — | — | — | — | — | — | — | no windows, 0 windows |

K2: too shallow to time transit by transit; all 32 transits folded at one period: T0 2457343.10841 ± 0.00123, P 2.4943427 ± 0.000132 d, 223 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-130 b subtracted; 3,060 points over 80.9507 d, white noise 90.15 ppm; periods 0.5 to 40.475 d; the periodogram's noise floor is SNR 9.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.55933 d | 2750 | 2.38 | 38.39 | 1 | alias (1 transit with data) |
| 38.02821 d | 2606 | 3.59 | 37.82 | 1 | alias (1 transit with data; odd/even depths differ by 21.9σ (232 and 2606 ppm): an eclipsing binary at 76.0564 d?) |
| 40.4617 d | 2571 | 3.67 | 37.7 | 1 | untested (1 transit with data) |
| 39.74098 d | 2538 | 3.64 | 37.63 | 1 | alias (1 transit with data; odd/even depths differ by 21.4σ (124 and 2606 ppm): an eclipsing binary at 79.4820 d?) |
| 27.23212 d | 2600 | 4.13 | 37.37 | 1 | threshold (1 transit with data; odd/even depths differ by 23.2σ (89 and 2605 ppm): an eclipsing binary at 54.4642 d?) |

![Periodogram, K2](figures/residual_k2.svg)

