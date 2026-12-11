# K2-382

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 187960878 | 1 | 2 min | 15,387 | 2460803 to 2460828 |
| K2 | ktwo217977895 | 1 | 29 min | 3,195 | 2457302 to 2457383 |

## K2-382 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 7.66 | 0.06206 +0.00458 −0.00481 | 89.31 +0.48 −0.70 | 0.192 +0.174 −0.133 | 15.65 +0.78 −0.84 | 10.951 +0.493 −0.490 | 3851 +590 −574 | ok, 1 window |
| K2 | 4 | 2 | 8.89 | 0.21043 +0.23314 −0.14630 | 85.53 +0.78 −0.88 | 1.168 +0.240 −0.166 | 15.22 +1.06 −0.73 | 3.622 +0.308 −0.254 | 44281 +152473 −40168 | ok, 2 windows |

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 3 times over 9.4 yr; T0 2458551.314724 ± 0.006510, P 21.70072154 ± 8.7e-5 d; χ²ᵣ 4.362, scatter 9.926 min (median error 7.66 min). No flag.

![O − C of K2-382 b](figures/K2-382_b_oc.svg)

![K2-382 b folded, TESS](figures/K2-382_b_tess_fold.svg)

![K2-382 b folded, K2](figures/K2-382_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-382 b subtracted; 15,316 points over 25.0171 d, white noise 4751 ppm; periods 0.5 to 12.509 d; the periodogram's noise floor is SNR 1.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.638788 d | 3902 | 5.04 | 7.518 | 33 | threshold |
| 1.277319 d | 3980 | 5 | 5.318 | 16 | alias |
| 1.916334 d | 4550 | 4.29 | 4.862 | 11 | alias |
| 3.196298 d | 5430 | 3.62 | 4.403 | 7 | candidate |
| 2.555899 d | 4617 | 3.65 | 4.197 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-382 b subtracted; 3,037 points over 80.5828 d, white noise 126.8 ppm; periods 0.5 to 40.291 d; the periodogram's noise floor is SNR 13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.70801 d | 9690 | 1.74 | 65.58 | 1 | alias (1 transit with data) |
| 20.36342 d | 9482 | 1.72 | 65.57 | 1 | unstable (1 transit with data) |
| 23.2071 d | 9997 | 1.64 | 65.35 | 1 | unstable (1 transit with data) |
| 29.33503 d | 9756 | 1.78 | 64.94 | 1 | alias (1 transit with data) |
| 21.2762 d | 8511 | 2.65 | 61.51 | 1 | residue (1 transit with data; odd/even depths differ by 41.0σ (79 and 8471 ppm): an eclipsing binary at 42.5524 d?) |

![Periodogram, K2](figures/residual_k2.svg)

