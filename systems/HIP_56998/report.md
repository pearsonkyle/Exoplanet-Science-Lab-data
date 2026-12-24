# HIP 56998

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 397362481 | 5 | 2 min | 86,960 | 2460014 to 2461099 |

## HD 101581 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 19.9) | — | 0.01344 +0.00043 −0.00047 | 87.86 +0.35 −0.32 | 0.593 +0.061 −0.077 | 15.82 +0.75 −0.66 | 1.771 +0.074 −0.057 | 181 +12 −12 | ok, 27 windows |

TESS: too shallow to time transit by transit; all 32 transits folded at one period: T0 2460555.22805 ± 0.00154, P 4.4659604 ± 0.0000219 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 101581 b folded, TESS](figures/HD_101581_b_tess_fold.svg)

## HD 101581 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 18.3) | — | 0.01423 +0.00044 −0.00044 | 87.85 +0.18 −0.18 | 0.738 +0.028 −0.034 | 19.63 +0.90 −0.85 | 1.679 +0.042 −0.032 | 203 +13 −12 | ok, 22 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2460556.85973 ± 0.00147, P 6.2039797 ± 0.0000291 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 101581 c folded, TESS](figures/HD_101581_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 101581 b, HD 101581 c, TOI-6276.03 subtracted; 86,540 points over 1084.97 d, white noise 243.1 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 5.84. Listed: 3.061938 d (71.81 ppm, SNR 9.427, 39 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.02628 d | 217.6 | 2.94 | 10.76 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (160 and 361 ppm): an eclipsing binary at 68.0526 d?) |
| 71.45615 d | 277.1 | 2.71 | 10.4 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 51.04011 d | 277.1 | 2.71 | 10.4 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 77.59906 d | 311 | 2.5 | 9.891 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 84.06565 d | 310.5 | 2.5 | 9.876 | 2 | alias (single event: one transit carries 84% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)
