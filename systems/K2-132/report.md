# K2-132

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 152852327 | 3 | 2 min | 41,034 | 2459282 to 2460799 |
| K2 | ktwo228754001 | 1 | 29 min | 2,363 | 2457583 to 2457652 |

## K2-132 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 5 | 25.4 | 0.03141 +0.00123 −0.00124 | 79.22 +1.30 −1.32 | 0.656 +0.055 −0.057 | 4.94 +0.22 −0.20 | 8.561 +0.271 −0.313 | 987 +79 −76 | ok, 5 windows |
| K2 | 3 | 3 | 9.52 | 0.02911 +0.00091 −0.00094 | 78.59 +1.11 −1.16 | 0.697 +0.037 −0.048 | 4.93 +0.21 −0.21 | 8.195 +0.240 −0.237 | 847 +54 −54 | ok, 3 windows |

**All missions on one line:** 8 times over 8.7 yr; T0 2458076.318013 ± 0.003160, P 9.17249538 ± 3.4e-5 d; χ²ᵣ 0.4038, scatter 14.08 min (median error 16.9 min). No flag.

Period change (not significant): 1129 ± 2840 ms/yr (ΔBIC 1.921).

![O − C of K2-132 b](figures/K2-132_b_oc.svg)

![K2-132 b folded, TESS](figures/K2-132_b_tess_fold.svg)

![K2-132 b folded, K2](figures/K2-132_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-132 b subtracted; 40,874 points over 1516.49 d, white noise 1762 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.2366 d | 899.8 | 6.53 | 8.462 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 37.60111 d | 899.8 | 6.53 | 8.462 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 42.97269 d | 899.8 | 6.53 | 8.462 | 2 | untested (single event: one transit carries 80% of the SNR²) |
| 34.97777 d | 899.8 | 6.53 | 8.462 | 2 | untested (single event: one transit carries 80% of the SNR²) |
| 33.42321 d | 899.8 | 6.53 | 8.462 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-132 b subtracted; 2,282 points over 69.039 d, white noise 189.3 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 9.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.79571 d | 6066 | 5.4 | 32.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.3σ; odd/even depths differ by 17.4σ (35 and 7788 ppm): an eclipsing binary at 49.5914 d?) |
| 23.9381 d | 4792 | 5.91 | 29.53 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.1σ; odd/even depths differ by 22.3σ (84 and 7654 ppm): an eclipsing binary at 47.8762 d?) |
| 13.02002 d | 4409 | 3.94 | 25.49 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, -17.4σ; another planet's transit or a gap's edge?)) |
| 13.58509 d | 3533 | 5.71 | 25.02 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.0σ; odd/even depths differ by 13.9σ (4717 and 96 ppm): an eclipsing binary at 27.1702 d?) |
| 16.60437 d | 3035 | 5.13 | 22.57 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 22.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.1σ; odd/even depths differ by 25.6σ (7110 and 146 ppm): an eclipsing binary at 33.2087 d?) |

![Periodogram, K2](figures/residual_k2.svg)

