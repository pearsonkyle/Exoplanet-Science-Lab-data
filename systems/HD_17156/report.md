# HD 17156

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 302773669 | 8 | 2 min | 122,287 | 2458791 to 2460663 |

## HD 17156 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 0.31 | 0.07461 +0.00026 −0.00030 | 86.43 +0.21 −0.19 | 0.495 +0.020 −0.023 | 23.08 +0.31 −0.29 | 3.141 +0.008 −0.008 | 5567 +39 −44 | ok, 9 windows |

**All missions on one line:** 9 times over 4.5 yr; T0 2459700.160721 ± 0.000068, P 21.21643781 ± 2.6e-6 d; χ²ᵣ 0.4656, scatter 0.1832 min (median error 0.31 min). No flag.

Period change (not significant): 137.8 ± 349 ms/yr (ΔBIC 2.042).

![O − C of HD 17156 b](figures/HD_17156_b_oc.svg)

![HD 17156 b folded, TESS](figures/HD_17156_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 17156 b subtracted; 121,668 points over 1872.13 d, white noise 337.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.45004 d | 275.7 | 6.01 | 10.71 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 78.3292 d | 275.7 | 6.01 | 10.71 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 58.7469 d | 275.7 | 6.01 | 10.71 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 55.2912 d | 275.7 | 6.01 | 10.71 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 79.7184 d | 321.6 | 4.21 | 10.4 | 3 | alias (single event: one transit carries 82% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

