# K2-308

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 411697517 | 5 | 2 min | 92,558 | 2459174 to 2461046 |
| K2 | ktwo246865365 | 1 | 29 min | 3,359 | 2457821 to 2457901 |

## K2-308 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | folded (SNR 12.5) | — | 0.07508 +0.00379 −0.00322 | 87.11 +1.78 −1.40 | 0.403 +0.160 −0.234 | 8.01 +0.53 −0.62 | 3.210 +0.131 −0.132 | 5636 +584 −474 | ok, 37 windows |
| K2 | 23 | 23 | 3.87 | 0.07254 +0.00225 −0.00173 | 87.22 +1.64 −1.52 | 0.383 +0.160 −0.219 | 7.89 +0.51 −0.66 | 3.294 +0.060 −0.051 | 5262 +332 −247 | ok, 23 windows |

TESS: too shallow to time transit by transit; all 48 transits folded at one period: T0 2460108.98163 ± 0.00268, P 3.3863208 ± 0.0000168 d, 5400 ppm in the fold.

**All missions on one line:** 23 times over 0.2 yr; T0 2457857.085026 ± 0.000489, P 3.38621731 ± 7.9e-5 d; χ²ᵣ 1.11, scatter 5.52 min (median error 3.87 min). No flag.

No period stands out in the O − C.

![O − C of K2-308 b](figures/K2-308_b_oc.svg)

![K2-308 b folded, TESS](figures/K2-308_b_tess_fold.svg)

![K2-308 b folded, K2](figures/K2-308_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-308 b subtracted; 92,173 points over 1871.6 d, white noise 22450 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 5.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.92711 d | 16200 | 2.09 | 7.087 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 50.61808 d | 16200 | 2.09 | 7.087 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 37.96356 d | 16200 | 2.09 | 7.087 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 30.37085 d | 16200 | 2.09 | 7.087 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 66.43622 d | 16200 | 2.09 | 7.086 | 2 | alias (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-308 b subtracted; 3,246 points over 80.0518 d, white noise 608.5 ppm; periods 0.5 to 40.026 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.39854 d | 21430 | 3.66 | 58.82 | 1 | alias (1 transit with data) |
| 39.226 d | 19980 | 4.76 | 58.02 | 1 | alias (1 transit with data; odd/even depths differ by 35.8σ (540 and 20215 ppm): an eclipsing binary at 78.4520 d?) |
| 33.31627 d | 21760 | 3.25 | 57.56 | 1 | alias (1 transit with data; odd/even depths differ by 31.8σ (263 and 21888 ppm): an eclipsing binary at 66.6325 d?) |
| 38.7347 d | 19940 | 5.18 | 57.43 | 1 | threshold (1 transit with data; odd/even depths differ by 35.3σ (239 and 20217 ppm): an eclipsing binary at 77.4694 d?) |
| 31.46714 d | 23380 | 2.3 | 54.37 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

