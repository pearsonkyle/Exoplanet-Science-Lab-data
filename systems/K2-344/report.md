# K2-344

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 203289099 | 5 | 2 min, 3 min | 64,587 | 2459500 to 2461063 |
| K2 | ktwo212081533 | 1 | 29 min | 3,405 | 2458096 to 2458175 |

## K2-344 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | folded (SNR 9.66) | — | 0.02961 +0.00157 −0.00160 | 89.46 +0.38 −0.58 | 0.145 +0.154 −0.100 | 15.29 +0.30 −0.30 | 1.699 +0.042 −0.053 | 877 +96 −92 | ok, 25 windows |
| K2 | 22 | folded (SNR 21.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2460280.31832 ± 0.00195, P 3.3557047 ± 0.0000145 d, 887 ppm in the fold.

K2: too shallow to time transit by transit; all 24 transits folded at one period: T0 2458136.02692 ± 0.00141, P 3.3565446 ± 0.000206 d, 1010 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-344 b folded, TESS](figures/K2-344_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-344 b subtracted; 64,341 points over 1562.58 d, white noise 2956 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5236952 d | 456.2 | 0.421 | 6.317 | 172 | candidate |
| 9.344979 d | 1430 | 0.637 | 6.118 | 11 | candidate |
| 2.158952 d | 761.7 | 0.428 | 5.318 | 43 | candidate |
| 8.567804 d | 1128 | 0.691 | 5.285 | 12 | candidate |
| 3.129093 d | 556.8 | 1.09 | 5.238 | 31 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-344 b subtracted; 3,293 points over 79.4531 d, white noise 149.5 ppm; periods 0.5 to 39.727 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.06694 d | 2584 | 1.9 | 15.09 | 1 | alias (1 transit with data) |
| 18.18157 d | 2584 | 1.89 | 15.09 | 1 | alias (1 transit with data) |
| 26.61803 d | 1214 | 3.37 | 13.22 | 3 | candidate (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 34.0; odd/even depths differ by 6.8σ; odd/even depths differ by 8.8σ (10 and 1551 ppm): an eclipsing binary at 53.2361 d?) |
| 15.55889 d | 1528 | 0.897 | 12.71 | 0 | threshold (0 transits with data) |
| 19.23981 d | 1672 | 1.91 | 12.27 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ) |

![Periodogram, K2](figures/residual_k2.svg)

