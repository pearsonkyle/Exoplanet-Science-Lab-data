# K2-385

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo220459477 | 1 | 29 min | 3,222 | 2457392 to 2457471 |

## K2-385 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 32 | folded (SNR 9.45) | — | — | — | — | — | — | — | no windows, 0 windows |

K2: too shallow to time transit by transit; all 33 transits folded at one period: T0 2457431.54718 ± 0.00196, P 2.3812075 ± 0.000206 d, 442 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-385 b subtracted; 3,073 points over 78.4986 d, white noise 305.5 ppm; periods 0.5 to 39.249 d; the periodogram's noise floor is SNR 9.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.99108 d | 10140 | 2.81 | 46.81 | 1 | alias (1 transit with data; odd/even depths differ by 27.9σ (10416 and 652 ppm): an eclipsing binary at 75.9822 d?) |
| 27.50574 d | 9561 | 4.18 | 45.34 | 1 | threshold (1 transit with data; odd/even depths differ by 29.8σ (9561 and -156 ppm): an eclipsing binary at 55.0115 d?; secondary eclipse at phase 0.726, 1113 ppm (SNR 10.1): the planet's dayside, or an eclipsing binary) |
| 39.21795 d | 9586 | 3.66 | 45.29 | 1 | alias (1 transit with data; odd/even depths differ by 29.2σ (9954 and 668 ppm): an eclipsing binary at 78.4359 d?) |
| 35.31907 d | 10910 | 1.83 | 41.42 | 1 | alias (1 transit with data) |
| 31.62277 d | 10990 | 1.76 | 41.07 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
