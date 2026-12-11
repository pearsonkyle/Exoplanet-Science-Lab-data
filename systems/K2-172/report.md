# K2-172

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo206082454 | 1 | 29 min | 3,140 | 2456977 to 2457046 |

## K2-172 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 5 | 5 | 8.1 | 0.01707 +0.00057 −0.00061 | 89.49 +0.34 −0.30 | 0.249 +0.141 −0.166 | 28.01 +0.94 −0.98 | 3.830 +0.121 −0.148 | 291 +20 −20 | ok, 5 windows |

**All missions on one line:** 5 times over 0.2 yr; T0 2457010.923829 ± 0.004310, P 14.31598512 ± 3.2e-3 d; χ²ᵣ 3, scatter 10.54 min (median error 8.1 min). No flag.

![O − C of K2-172 b](figures/K2-172_b_oc.svg)

![K2-172 b folded, K2](figures/K2-172_b_k2_fold.svg)

## K2-172 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 2.25 | 0.03282 +0.00066 −0.00081 | 89.64 +0.22 −0.16 | 0.290 +0.116 −0.174 | 45.74 +1.59 −1.65 | 4.875 +0.114 −0.084 | 1077 +44 −53 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![K2-172 c folded, K2](figures/K2-172_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-172 b, K2-172 c subtracted; 3,101 points over 69.0796 d, white noise 88.79 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.2061 d | 121.4 | 7.1 | 11.11 | 7 | candidate (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 30.8; odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (71 and 160 ppm): an eclipsing binary at 22.4122 d?) |
| 11.51846 d | 165.8 | 4.63 | 9.757 | 6 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.4σ (79 and 264 ppm): an eclipsing binary at 23.0369 d?) |
| 13.55745 d | 187.5 | 3.03 | 9.035 | 6 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 10.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (102 and 270 ppm): an eclipsing binary at 27.1149 d?) |
| 8.596251 d | 165.8 | 2.54 | 9.035 | 9 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (51 and 263 ppm): an eclipsing binary at 17.1925 d?) |
| 9.110458 d | 146.5 | 3.31 | 8.575 | 8 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (52 and 227 ppm): an eclipsing binary at 18.2209 d?) |

![Periodogram, K2](figures/residual_k2.svg)

