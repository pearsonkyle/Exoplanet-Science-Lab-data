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

**K2:** K2-385 b subtracted; 3,091 points over 78.4986 d, white noise 303 ppm; periods 0.5 to 39.249 d; the periodogram's noise floor is SNR 9.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.99108 d | 10140 | 2.81 | 48.08 | 1 | threshold (1 transit with data; odd/even depths differ by 28.0σ (10416 and 651 ppm): an eclipsing binary at 75.9822 d?) |
| 39.21795 d | 9585 | 3.66 | 46.9 | 1 | alias (1 transit with data; odd/even depths differ by 29.6σ (9953 and 667 ppm): an eclipsing binary at 78.4359 d?) |
| 27.42908 d | 10870 | 1.63 | 45 | 1 | alias (1 transit with data) |
| 35.31907 d | 10900 | 1.83 | 42.09 | 1 | alias (1 transit with data) |
| 27.73356 d | 7670 | 3.11 | 41.79 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -19.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ; odd/even depths differ by 36.7σ (10147 and -45 ppm): an eclipsing binary at 55.4671 d?; secondary eclipse at phase 0.726, 1490 ppm (SNR 9.8): the planet's dayside, or an eclipsing binary) |

![Periodogram, K2](figures/residual_k2.svg)

