# K2-284

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 5882269 | 4 | 2 min | 63,191 | 2459474 to 2460259 |
| K2 | ktwo247267267 | 1 | 29 min | 3,375 | 2457822 to 2457901 |

## K2-284 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | folded (SNR 15.3) | — | 0.04476 +0.00157 −0.00146 | 89.00 +0.57 −0.49 | 0.297 +0.132 −0.165 | 16.96 +0.61 −0.59 | 2.148 +0.068 −0.062 | 2003 +143 −128 | ok, 19 windows |
| K2 | 14 | 9 | 6.55 | 0.04355 +0.00155 −0.00139 | 89.06 +0.59 −0.54 | 0.276 +0.152 −0.169 | 16.97 +0.53 −0.57 | 2.154 +0.078 −0.081 | 1896 +138 −119 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 22 transits folded at one period: T0 2459868.15737 ± 0.00182, P 4.7948215 ± 0.0000384 d, 1920 ppm in the fold.

**All missions on one line:** 9 times over 0.2 yr; T0 2457868.700562 ± 0.001560, P 4.79507296 ± 3.1e-4 d; χ²ᵣ 0.3449, scatter 5.33 min (median error 6.55 min). No flag.

![O − C of K2-284 b](figures/K2-284_b_oc.svg)

![K2-284 b folded, TESS](figures/K2-284_b_tess_fold.svg)

![K2-284 b folded, K2](figures/K2-284_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-284 b subtracted; 62,960 points over 785.261 d, white noise 3506 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.5401 d | 3254 | 2.74 | 10.04 | 2 | alias (single event: one transit carries 75% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (4501 and 2339 ppm): an eclipsing binary at 87.0802 d?) |
| 54.46224 d | 3114 | 3.52 | 9.853 | 2 | untested (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 13, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (4491 and 2090 ppm): an eclipsing binary at 108.9245 d?) |
| 41.6476 d | 3112 | 3.52 | 9.85 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 18, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (2090 and 4492 ppm): an eclipsing binary at 83.2952 d?) |
| 46.41779 d | 2943 | 3.23 | 9.7 | 2 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 16, 2.8σ; another planet's transit or a gap's edge?)) |
| 41.12151 d | 2498 | 2.74 | 9.283 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 18, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.7σ (1094 and 3274 ppm): an eclipsing binary at 82.2430 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-284 b subtracted; 3,275 points over 79.541 d, white noise 267.3 ppm; periods 0.5 to 39.771 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.95249 d | 8340 | 0.649 | 15.93 | 0 |  (0 transits with data) |
| 26.09115 d | 5027 | 1.78 | 15.86 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (3401 and 5930 ppm): an eclipsing binary at 52.1823 d?) |
| 22.51968 d | 6133 | 0.908 | 15.55 | 0 |  (0 transits with data) |
| 31.98131 d | 5930 | 2.79 | 15.3 | 1 | threshold (1 transit with data; odd/even depths differ by 7.6σ (817 and 5864 ppm): an eclipsing binary at 63.9626 d?) |
| 15.41038 d | 5636 | 0.869 | 14.26 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

