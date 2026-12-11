# K2-196

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212691422 | 2 | 29 min, 59 s | 99,907 | 2457218 to 2458247 |

## K2-196 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 4 | 3 | 9.38 | 0.01939 +0.00043 −0.00043 | 89.74 +0.18 −0.27 | 0.132 +0.129 −0.093 | 28.26 +1.54 −0.70 | 13.187 +0.203 −0.844 | 376 +17 −16 | ok, 3 windows |

**All missions on one line:** 3 times over 2.6 yr; T0 2458146.004323 ± 0.018300, P 48.32111526 ± 4.0e-3 d; χ²ᵣ 28.36, scatter 26.62 min (median error 9.38 min). No flag.

![O − C of K2-196 b](figures/K2-196_b_oc.svg)

![K2-196 b folded, K2](figures/K2-196_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-196 b subtracted; 99,514 points over 1028.62 d, white noise 211.1 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.77372 d | 558.9 | 4.05 | 12.36 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?)) |
| 69.23462 d | 558.9 | 4.05 | 12.36 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?)) |
| 60.58029 d | 558.9 | 4.05 | 12.36 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?)) |
| 57.01675 d | 558.1 | 4.05 | 12.35 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.9σ (298 and 1194 ppm): an eclipsing binary at 114.0335 d?) |
| 64.61898 d | 558 | 4.05 | 12.35 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.9σ (298 and 1194 ppm): an eclipsing binary at 129.2380 d?) |

![Periodogram, K2](figures/residual_k2.svg)

