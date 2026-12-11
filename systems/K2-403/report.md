# K2-403

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 365007485 | 3 | 2 min | 47,646 | 2459527 to 2460286 |
| K2 | ktwo248758353 | 1 | 29 min | 3,368 | 2457906 to 2457985 |

## K2-403 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 3.88 | 0.05297 +0.01239 −0.00379 | 89.36 +0.41 −0.65 | 0.495 +0.380 −0.304 | 44.97 +4.87 −8.48 | 5.257 +0.441 −1.133 | 2806 +1467 −387 | ok, 1 window |
| K2 | 3 | 3 | 1.77 | 0.05195 +0.00185 −0.00132 | 89.55 +0.29 −0.29 | 0.384 +0.178 −0.238 | 49.01 +3.30 −5.08 | 5.129 +0.103 −0.091 | 2699 +196 −135 | ok, 3 windows |

**All missions on one line:** 4 times over 4.5 yr; T0 2458076.894099 ± 0.016400, P 33.59193049 ± 1.3e-3 d; χ²ᵣ 498.4, scatter 30.24 min (median error 3.88 min). No flag.

![O − C of K2-403 b](figures/K2-403_b_oc.svg)

![K2-403 b folded, TESS](figures/K2-403_b_tess_fold.svg)

![K2-403 b folded, K2](figures/K2-403_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-403 b subtracted; 47,483 points over 759.018 d, white noise 2797 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.50487 d | 8668 | 0.684 | 12.21 | 1 |  (1 transit with data) |
| 24.89766 d | 8540 | 0.7 | 12.16 | 1 |  (1 transit with data) |
| 21.60308 d | 5466 | 0.667 | 10.81 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.2σ (2503 and 8762 ppm): an eclipsing binary at 43.2062 d?) |
| 23.85652 d | 4201 | 0.812 | 10.8 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (2408 and 7787 ppm): an eclipsing binary at 47.7130 d?) |
| 25.84389 d | 5117 | 0.686 | 10.24 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-403 b subtracted; 3,259 points over 79.4187 d, white noise 91.55 ppm; periods 0.5 to 39.709 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.6971 d | 2483 | 3.83 | 29.35 | 1 | alias (1 transit with data; odd/even depths differ by 16.8σ (2499 and 105 ppm): an eclipsing binary at 55.3942 d?) |
| 35.67985 d | 2490 | 3.83 | 29.24 | 1 | unstable (1 transit with data; odd/even depths differ by 17.9σ (2499 and 125 ppm): an eclipsing binary at 71.3597 d?) |
| 36.87604 d | 2222 | 4.96 | 28.79 | 1 | unstable (1 transit with data) |
| 31.61473 d | 2194 | 4.72 | 28.49 | 1 | unstable (1 transit with data; odd/even depths differ by 16.7σ (2302 and 245 ppm): an eclipsing binary at 63.2295 d?) |
| 38.62456 d | 2488 | 3.48 | 28.22 | 1 | unstable (1 transit with data; odd/even depths differ by 18.1σ (2533 and 92 ppm): an eclipsing binary at 77.2491 d?) |

![Periodogram, K2](figures/residual_k2.svg)

