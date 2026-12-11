# K2-81

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 59040029 | 5 | 2 min | 73,650 | 2459448 to 2460259 |
| K2 | ktwo210448987 | 1 | 29 min | 2,945 | 2457062 to 2457133 |

## K2-81 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 4.55) | — | — | — | — | — | — | — | not run |
| K2 | 10 | folded (SNR 9.83) | — | 0.34668 +0.18762 −0.20448 | 83.77 +1.87 −1.79 | 2.164 +0.661 −0.635 | 20.00 +1.33 −1.16 | 0.000 +0.000 −0.000 | 120190 +165294 −99968 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.55; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2457094.85305 ± 0.00258, P 6.1011975 ± 0.000774 d, 995 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-81 b folded, K2](figures/K2-81_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-81 b subtracted; 73,379 points over 811.666 d, white noise 6648 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.42457 d | 5933 | 0.67 | 6.828 | 4 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 20, 3.5σ; another planet's transit or a gap's edge?)) |
| 28.92958 d | 6041 | 0.831 | 6.679 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 26, 3.5σ; another planet's transit or a gap's edge?)) |
| 32.89157 d | 4472 | 0.94 | 6.124 | 4 | candidate |
| 31.66078 d | 5519 | 0.928 | 6.007 | 3 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 24, 3.9σ; another planet's transit or a gap's edge?)) |
| 10.89229 d | 2156 | 1.66 | 5.814 | 9 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 69, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-81 b subtracted; 2,837 points over 70.4486 d, white noise 273 ppm; periods 0.5 to 35.224 d; the periodogram's noise floor is SNR 10.7. Listed: 23.38575 d (8672 ppm, SNR 52.47, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.38575 d | 8672 | 3.95 | 52.47 | 2 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 1, -11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.5σ; odd/even depths differ by 17.6σ (5820 and 11735 ppm): an eclipsing binary at 46.7715 d?) |
| 21.48436 d | 12380 | 4.14 | 49.45 | 1 | alias (1 transit with data) |
| 34.76741 d | 11780 | 4.2 | 49.37 | 1 | alias (1 transit with data; odd/even depths differ by 30.6σ (40 and 11718 ppm): an eclipsing binary at 69.5348 d?) |
| 20.23287 d | 14030 | 1.88 | 46.85 | 1 | alias (1 transit with data) |
| 25.24535 d | 9292 | 2.93 | 43.55 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -20.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.2σ; odd/even depths differ by 32.3σ (635 and 12721 ppm): an eclipsing binary at 50.4907 d?) |

![Periodogram, K2](figures/residual_k2.svg)

