# K2-97

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366568760 | 7 | 2 min | 111,182 | 2458492 to 2460717 |
| K2 | ktwo211351816 | 2 | 29 min, 59 s | 74,726 | 2457140 to 2458302 |

## K2-97 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 11.8) | — | 0.03553 +0.00345 −0.00261 | 77.98 +1.09 −1.13 | 0.946 +0.012 −0.014 | 4.54 +0.38 −0.33 | 6.075 +0.348 −0.286 | 1262 +257 −178 | ok, 18 windows |
| K2 | 15 | 8 | 18.8 | 0.03471 +0.00166 −0.00147 | 75.05 +1.51 −1.71 | 0.890 +0.023 −0.026 | 4.29 +0.36 −0.33 | 6.698 +0.275 −0.254 | 1205 +118 −100 | ok, 8 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2459605.34559 ± 0.00433, P 8.4070049 ± 0.0000566 d, 828 ppm in the fold.

**All missions on one line:** 8 times over 3.1 yr; T0 2457520.368849 ± 0.013200, P 8.40717914 ± 2.2e-4 d; χ²ᵣ 11.22, scatter 62.5 min (median error 18.8 min). Flags: excess scatter.

Period change (not significant): -130700 ± 363000 ms/yr (ΔBIC 0.627).

![O − C of K2-97 b](figures/K2-97_b_oc.svg)

![K2-97 b folded, TESS](figures/K2-97_b_tess_fold.svg)

![K2-97 b folded, K2](figures/K2-97_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-97 b subtracted; 110,783 points over 2225.36 d, white noise 2580 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.98555 d | 8380 | 1.58 | 11.71 | 1 |  (1 transit with data) |
| 92.73004 d | 2767 | 1.34 | 9.107 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 23, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (3933 and 620 ppm): an eclipsing binary at 185.4601 d?) |
| 43.63637 d | 2078 | 2.08 | 7.982 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 50, 5.8σ; another planet's transit or a gap's edge?)) |
| 20.18771 d | 1564 | 1.39 | 7.633 | 6 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 110, 7.9σ; another planet's transit or a gap's edge?)) |
| 11.96452 d | 775.6 | 2.63 | 7.391 | 13 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 185, 7.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-97 b subtracted; 74,375 points over 1162.57 d, white noise 339.8 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.68144 d | 1723 | 5.5 | 14.24 | 3 | candidate (one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |
| 83.36339 d | 2053 | 5.52 | 12.44 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (1763 and 4179 ppm): an eclipsing binary at 166.7268 d?) |
| 72.24827 d | 2052 | 5.52 | 12.44 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1763 and 4182 ppm): an eclipsing binary at 144.4965 d?) |
| 63.74847 d | 2052 | 5.52 | 12.43 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1763 and 4180 ppm): an eclipsing binary at 127.4969 d?) |
| 57.03811 d | 2052 | 5.52 | 12.43 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1763 and 4182 ppm): an eclipsing binary at 114.0762 d?) |

![Periodogram, K2](figures/residual_k2.svg)

