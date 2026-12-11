# K2-62

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 434094657 | 2 | 2 min | 25,661 | 2459448 to 2460828 |
| K2 | ktwo206096602 | 1 | 29 min | 3,145 | 2456977 to 2457046 |

## K2-62 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.93) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 9 | 2.76 | 0.02991 +0.00076 −0.00068 | 87.61 +0.16 −0.17 | 0.820 +0.020 −0.024 | 19.64 +0.86 −0.82 | 1.617 +0.048 −0.041 | 895 +46 −40 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.93; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 0.2 yr; T0 2457009.372558 ± 0.000808, P 6.67198550 ± 2.8e-4 d; χ²ᵣ 1.627, scatter 3.121 min (median error 2.76 min). No flag.

![O − C of K2-62 b](figures/K2-62_b_oc.svg)

![K2-62 b folded, K2](figures/K2-62_b_k2_fold.svg)

## K2-62 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.56) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 2.8 | 0.03152 +0.00163 −0.00132 | 88.52 +0.07 −0.08 | 0.919 +0.013 −0.014 | 35.44 +1.57 −1.46 | 1.635 +0.075 −0.068 | 993 +105 −82 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.56; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2457007.741308 ± 0.001030, P 16.19733100 ± 9.6e-4 d; χ²ᵣ 0.08122, scatter 0.6327 min (median error 2.8 min). No flag.

![O − C of K2-62 c](figures/K2-62_c_oc.svg)

![K2-62 c folded, K2](figures/K2-62_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-62 b, K2-62 c subtracted; 25,542 points over 1380.6 d, white noise 2263 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.116526 d | 896.5 | 0.302 | 6.198 | 34 | candidate |
| 1.444763 d | 712.7 | 0.569 | 5.919 | 26 | candidate |
| 0.5915672 d | 549 | 0.379 | 5.61 | 59 | candidate |
| 0.6205528 d | 357.2 | 0.937 | 5.606 | 58 | candidate |
| 3.653576 d | 749.8 | 1.07 | 5.508 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-62 b, K2-62 c subtracted; 3,099 points over 69.0796 d, white noise 84.22 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.89903 d | 129.5 | 3.81 | 6.163 | 4 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 2, -2.9σ; another planet's transit or a gap's edge?)) |
| 1.480037 d | 144.9 | 0.2 | 5.63 | 0 |  (0 transits with data) |
| 2.496812 d | 51.96 | 2.89 | 5.593 | 26 | candidate |
| 5.454813 d | 76.61 | 3 | 5.565 | 12 | alias (single event: one transit carries 52% of the SNR²) |
| 3.298069 d | 86.99 | 1.22 | 5.495 | 7 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

