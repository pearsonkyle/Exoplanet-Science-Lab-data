# K2-353

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 115010361 | 4 | 30 min, 10 min, 2 min | 16,490 | 2458930 to 2460799 |
| K2 | ktwo251554286 | 1 | 29 min | 2,806 | 2458180 to 2458247 |

## K2-353 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 10.1 | 0.05200 +0.00191 −0.00209 | 88.35 +0.12 −0.11 | 0.725 +0.030 −0.037 | 25.23 +0.78 −0.81 | 3.574 +0.118 −0.112 | 2704 +202 −213 | ok, 4 windows |
| K2 | 3 | 3 | 2.39 | 0.04922 +0.00089 −0.00091 | 88.28 +0.10 −0.10 | 0.760 +0.022 −0.025 | 25.25 +0.77 −0.77 | 3.389 +0.077 −0.073 | 2423 +89 −89 | ok, 3 windows |

**All missions on one line:** 7 times over 4.1 yr; T0 2458437.306912 ± 0.000948, P 15.46587063 ± 2.9e-5 d; χ²ᵣ 0.7521, scatter 8.075 min (median error 4.29 min). No flag.

![O − C of K2-353 b](figures/K2-353_b_oc.svg)

![K2-353 b folded, TESS](figures/K2-353_b_tess_fold.svg)

![K2-353 b folded, K2](figures/K2-353_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-353 b subtracted; 16,370 points over 1869.05 d, white noise 1244 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.37041 d | 468.3 | 1.82 | 6.222 | 29 | candidate |
| 10.4292 d | 1095 | 1.21 | 6.211 | 7 | candidate |
| 33.159 d | 1668 | 2.02 | 5.633 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 1.83701 d | 508.5 | 0.987 | 5.6 | 29 | candidate |
| 5.354614 d | 725.5 | 1.3 | 5.477 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-353 b subtracted; 2,688 points over 66.9464 d, white noise 144.9 ppm; periods 0.5 to 33.473 d; the periodogram's noise floor is SNR 12.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.87645 d | 10450 | 2.85 | 59.69 | 1 | alias (1 transit with data) |
| 29.56399 d | 10370 | 2.91 | 59.62 | 1 | alias (1 transit with data) |
| 33.45818 d | 10340 | 3.05 | 59.41 | 1 | threshold (1 transit with data; odd/even depths differ by 35.6σ (670 and 10308 ppm): an eclipsing binary at 66.9164 d?) |
| 32.8257 d | 10070 | 4.22 | 58.81 | 1 | alias (1 transit with data) |
| 23.45101 d | 10950 | 2.12 | 55.71 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

