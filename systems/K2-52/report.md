# K2-52

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo203776696 | 1 | 29 min | 2,410 | 2456894 to 2456972 |

## K2-52 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 14 | 14 | 6.98 | 0.07246 +0.00154 −0.00134 | 87.00 +2.08 −2.31 | 0.275 +0.183 −0.187 | 5.29 +0.19 −0.36 | 5.329 +0.094 −0.084 | 5250 +225 −193 | ok, 14 windows |

**All missions on one line:** 14 times over 0.1 yr; T0 2456917.236531 ± 0.001280, P 3.53434999 ± 2.9e-4 d; χ²ᵣ 0.9249, scatter 7.089 min (median error 6.98 min). No flag.

No period stands out in the O − C.

![O − C of K2-52 b](figures/K2-52_b_oc.svg)

![K2-52 b folded, K2](figures/K2-52_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-52 b subtracted; 2,234 points over 65.5042 d, white noise 1218 ppm; periods 0.5 to 29.481 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.43719 d | 4936 | 1.5 | 7.724 | 1 |  (1 transit with data) |
| 24.46447 d | 4838 | 2.45 | 7.601 | 1 |  (1 transit with data) |
| 20.29553 d | 2654 | 2.47 | 6.848 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 2, 3.4σ; another planet's transit or a gap's edge?)) |
| 12.22866 d | 2464 | 1.93 | 6.279 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 3, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.6σ (4679 and 1046 ppm): an eclipsing binary at 24.4573 d?) |
| 17.52542 d | 2144 | 3.41 | 6.149 | 3 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

