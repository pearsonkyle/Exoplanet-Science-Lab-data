# K2-405

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 149496868 | 3 | 2 min | 47,565 | 2459527 to 2460285 |
| K2 | ktwo248874928 | 1 | 29 min | 3,358 | 2457906 to 2457985 |

## K2-405 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | folded (SNR 18.9) | — | 0.04562 +0.00162 −0.00158 | 88.77 +0.86 −1.38 | 0.252 +0.231 −0.174 | 11.61 +0.51 −1.08 | 2.285 +0.077 −0.064 | 2081 +151 −142 | ok, 20 windows |
| K2 | 23 | 21 | 3.23 | 0.04555 +0.00134 −0.00102 | 88.79 +0.84 −1.41 | 0.238 +0.228 −0.165 | 11.21 +0.43 −0.95 | 2.374 +0.055 −0.048 | 2075 +124 −92 | ok, 21 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459905.02337 ± 0.00203, P 3.4355113 ± 0.0000318 d, 2050 ppm in the fold.

**All missions on one line:** 21 times over 0.2 yr; T0 2457950.222924 ± 0.000961, P 3.43555419 ± 1.5e-4 d; χ²ᵣ 3.849, scatter 10.81 min (median error 3.23 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-405 b](figures/K2-405_b_oc.svg)

![K2-405 b folded, TESS](figures/K2-405_b_tess_fold.svg)

![K2-405 b folded, K2](figures/K2-405_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-405 b subtracted; 47,403 points over 758.936 d, white noise 3343 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.50241 d | 2290 | 4.26 | 8.769 | 2 | candidate (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.7σ (3945 and 1713 ppm): an eclipsing binary at 85.0048 d?) |
| 26.76078 d | 2287 | 4.26 | 8.747 | 2 | alias (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.7σ (3948 and 1713 ppm): an eclipsing binary at 53.5216 d?) |
| 40.14234 d | 2189 | 4.26 | 8.738 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 30.31068 d | 3645 | 1.31 | 8.17 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 31.62853 d | 3645 | 1.31 | 8.17 | 2 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-405 b subtracted; 3,234 points over 79.0918 d, white noise 176.2 ppm; periods 0.5 to 39.546 d; the periodogram's noise floor is SNR 5.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.0207 d | 3151 | 1.73 | 21.05 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, -4.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.988, 33% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 17.89494 d | 3961 | 1.3 | 19.16 | 1 | alias (1 transit with data) |
| 13.85522 d | 1197 | 4.92 | 17.72 | 5 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 48.0; odd/even depths differ by 9.4σ; odd/even depths differ by 9.4σ (2247 and 818 ppm): an eclipsing binary at 27.7104 d?) |
| 17.42408 d | 2073 | 1.4 | 17.55 | 1 | alias (1 transit with data) |
| 20.78876 d | 1435 | 4.02 | 16.71 | 4 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 60.1; odd/even depths differ by 12.3σ; odd/even depths differ by 12.7σ (213 and 2419 ppm): an eclipsing binary at 41.5775 d?) |

![Periodogram, K2](figures/residual_k2.svg)

