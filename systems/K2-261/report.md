# K2-261

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281731203 | 5 | 2 min | 74,814 | 2458544 to 2460286 |
| K2 | ktwo201498078 | 1 | 29 min | 3,537 | 2457906 to 2457985 |

## K2-261 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 1.83 | 0.05296 +0.00055 −0.00061 | 87.86 +0.59 −0.42 | 0.415 +0.065 −0.101 | 13.90 +0.59 −0.47 | 5.149 +0.034 −0.032 | 2804 +59 −64 | ok, 10 windows |
| K2 | 7 | 7 | 0.938 | 0.05423 +0.00058 −0.00058 | 87.51 +0.48 −0.41 | 0.472 +0.057 −0.075 | 13.56 +0.56 −0.48 | 5.144 +0.034 −0.033 | 2941 +63 −63 | ok, 7 windows |

**All missions on one line:** 17 times over 6.5 yr; T0 2458360.546073 ± 0.000256, P 11.63347870 ± 4.0e-6 d; χ²ᵣ 1.431, scatter 2.046 min (median error 1.76 min). No flag.

No period stands out in the O − C.

Period change (not significant): 251.1 ± 493 ms/yr (ΔBIC 2.462).

![O − C of K2-261 b](figures/K2-261_b_oc.svg)

![K2-261 b folded, TESS](figures/K2-261_b_tess_fold.svg)

![K2-261 b folded, K2](figures/K2-261_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-261 b subtracted; 74,541 points over 1741.14 d, white noise 1000 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.44122 d | 667.1 | 5.43 | 10 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 17, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (333 and 994 ppm): an eclipsing binary at 114.8824 d?) |
| 40.66042 d | 873.5 | 3.29 | 10 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 17, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (1238 and 542 ppm): an eclipsing binary at 81.3208 d?) |
| 54.36497 d | 757.2 | 4.18 | 9.789 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1132 and 388 ppm): an eclipsing binary at 108.7299 d?) |
| 64.24951 d | 756.5 | 4.18 | 9.78 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1132 and 388 ppm): an eclipsing binary at 128.4990 d?) |
| 36.30394 d | 648.3 | 3.29 | 9.033 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 19, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-261 b subtracted; 3,467 points over 79.5006 d, white noise 74.43 ppm; periods 0.5 to 39.75 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.34376 d | 497.5 | 1.26 | 10.84 | 2 | candidate (single event: one transit carries 66% of the SNR²; odd/even depths differ by 3.7σ (359 and 704 ppm): an eclipsing binary at 40.6875 d?) |
| 21.52685 d | 350 | 2.38 | 9.411 | 3 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 1, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 5.3σ (71 and 494 ppm): an eclipsing binary at 43.0537 d?) |
| 27.20427 d | 649.7 | 2.59 | 9.197 | 1 |  (1 transit with data; odd/even depths differ by 5.9σ (43 and 648 ppm): an eclipsing binary at 54.4085 d?) |
| 17.95877 d | 319 | 1.91 | 9.18 | 4 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 18.8) |
| 22.0161 d | 309.6 | 2.97 | 9.164 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 1, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.5σ (-11 and 442 ppm): an eclipsing binary at 44.0322 d?) |

![Periodogram, K2](figures/residual_k2.svg)

