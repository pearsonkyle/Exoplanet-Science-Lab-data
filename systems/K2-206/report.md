# K2-206

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257392778 | 3 | 2 min | 39,374 | 2459448 to 2460233 |
| K2 | ktwo220216730 | 1 | 29 min | 3,157 | 2457393 to 2457471 |

## K2-206 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.96) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 8.87 | 0.03292 +0.00085 −0.00089 | 89.87 +0.09 −0.14 | 0.069 +0.075 −0.049 | 31.51 +0.84 −0.70 | 4.558 +0.106 −0.124 | 1084 +57 −58 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.96; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2457433.169423 ± 0.002580, P 18.28970543 ± 1.8e-3 d; χ²ᵣ 0.8954, scatter 5.766 min (median error 8.87 min). No flag.

![O − C of K2-206 b](figures/K2-206_b_oc.svg)

![K2-206 b folded, K2](figures/K2-206_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-206 b subtracted; 39,200 points over 785.301 d, white noise 3861 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.446274 d | 1933 | 0.461 | 6.183 | 17 | candidate |
| 15.42398 d | 2469 | 1.03 | 5.977 | 4 | candidate |
| 12.25572 d | 1316 | 3.46 | 5.895 | 4 | alias |
| 14.32213 d | 1295 | 3.34 | 5.772 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 15.7965 d | 1128 | 3.49 | 5.718 | 5 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-206 b subtracted; 3,026 points over 77.9469 d, white noise 165.2 ppm; periods 0.5 to 38.973 d; the periodogram's noise floor is SNR 6.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.69851 d | 7790 | 0.588 | 28.89 | 0 |  (0 transits with data) |
| 19.19776 d | 5894 | 0.83 | 28.89 | 0 |  (0 transits with data) |
| 30.96451 d | 6266 | 1.27 | 27.29 | 0 | threshold (0 transits with data) |
| 37.42442 d | 4895 | 1.74 | 25.66 | 1 |  (1 transit with data) |
| 36.1961 d | 5959 | 2.41 | 23.63 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

