# K2-181

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366528389 | 8 | 2 min, 3 min | 107,787 | 2458492 to 2461063 |
| K2 | ktwo211355342 | 2 | 29 min | 5,296 | 2457140 to 2458302 |

## K2-181 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 6.57) | — | — | — | — | — | — | — | not run |
| K2 | 19 | folded (SNR 8.61) | — | 0.02012 +0.02113 −0.00634 | 86.42 +0.71 −2.96 | 0.878 +0.760 −0.156 | 14.20 +0.60 −0.56 | 1.936 +0.736 −1.936 | 405 +1296 −215 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.57; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 19 transits folded at one period: T0 2457722.89210 ± 0.00123, P 6.8939103 ± 0.0000252 d, 636 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-181 b folded, K2](figures/K2-181_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-181 b subtracted; 107,269 points over 2571.31 d, white noise 3532 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 109. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.80435 d | 127100 | 3.82 | 248.9 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 46, -14.1σ; another planet's transit or a gap's edge?)) |
| 94.2405 d | 138700 | 3.23 | 237.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, -30.6σ; another planet's transit or a gap's edge?)) |
| 68.51479 d | 41090 | 4.54 | 178.4 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 18753.8; odd/even depths differ by 143.4σ; odd/even depths differ by 143.8σ (67900 and 345 ppm): an eclipsing binary at 137.0296 d?) |
| 47.66246 d | 40660 | 4.54 | 177 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 18994.0; odd/even depths differ by 182.7σ; odd/even depths differ by 183.5σ (16695 and 114208 ppm): an eclipsing binary at 95.3249 d?; odd/even transits offset by 20.2 min (21.4σ): an eccentric eclipsing binary at 95.3249 d?) |
| 84.3259 d | 40200 | 4.54 | 176 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 19177.4; odd/even depths differ by 183.5σ; odd/even depths differ by 184.3σ (114200 and 16387 ppm): an eclipsing binary at 168.6518 d?; odd/even transits offset by -19.0 min (14.8σ): an eccentric eclipsing binary at 168.6518 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-181 b subtracted; 5,120 points over 1162.18 d, white noise 239.4 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 7.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.3132 d | 4470 | 2.28 | 18.93 | 2 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 21, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.9σ (6235 and 3756 ppm): an eclipsing binary at 106.6264 d?; odd/even transits offset by 29.0 min (14.2σ): an eccentric eclipsing binary at 106.6264 d?) |
| 64.45867 d | 2915 | 6.25 | 18.39 | 2 | candidate (single event: one transit carries 57% of the SNR²; secondary eclipse at phase 0.110, 45% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 58.92848 d | 3516 | 3.77 | 17.32 | 2 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 19, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ) |
| 62.20343 d | 2071 | 4.85 | 14.85 | 3 | residue (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 105.5; odd/even depths differ by 12.6σ; odd/even depths differ by 12.4σ (38 and 3563 ppm): an eclipsing binary at 124.4069 d?) |
| 15.49921 d | 1476 | 1.32 | 13.72 | 5 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 38.6) |

![Periodogram, K2](figures/residual_k2.svg)

