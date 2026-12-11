# HD 3167

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 318707987 | 1 | 2 min | 14,679 | 2460209 to 2460233 |
| K2 | ktwo220383386 | 1 | 29 min | 3,429 | 2457392 to 2457471 |

## HD 3167 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 14.7) | — | 0.01766 +0.00073 −0.00071 | 86.81 +1.90 −1.84 | 0.249 +0.143 −0.148 | 4.49 +0.09 −0.10 | 1.623 +0.045 −0.070 | 312 +26 −25 | ok, 21 windows |
| K2 | 80 | 73 | 5.3 | 0.01721 +0.00037 −0.00032 | 87.50 +1.64 −1.44 | 0.195 +0.113 −0.127 | 4.48 +0.09 −0.09 | 1.643 +0.029 −0.031 | 296 +13 −11 | ok, 73 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2460220.55843 ± 0.00138, P 0.9597813 ± 0.00019 d, 339 ppm in the fold.

**All missions on one line:** 73 times over 0.2 yr; T0 2457427.961202 ± 0.000367, P 0.95962461 ± 1.6e-5 d; χ²ᵣ 0.9603, scatter 5.593 min (median error 5.3 min). No flag.

No period stands out in the O − C.

![O − C of HD 3167 b](figures/HD_3167_b_oc.svg)

![HD 3167 b folded, TESS](figures/HD_3167_b_tess_fold.svg)

![HD 3167 b folded, K2](figures/HD_3167_b_k2_fold.svg)

## HD 3167 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 2.26 | 0.02946 +0.00088 −0.00085 | 89.37 +0.08 −0.07 | 0.508 +0.046 −0.060 | 44.32 +1.06 −0.92 | 4.762 +0.149 −0.087 | 868 +52 −49 | ok, 1 window |
| K2 | 3 | 3 | 3.17 | 0.03124 +0.00070 −0.00063 | 89.42 +0.09 −0.07 | 0.463 +0.050 −0.064 | 44.37 +1.00 −1.00 | 4.913 +0.112 −0.102 | 976 +44 −39 | ok, 3 windows |

**All missions on one line:** 4 times over 7.8 yr; T0 2458529.146431 ± 0.000985, P 29.84652106 ± 2.1e-5 d; χ²ᵣ 0.2905, scatter 1.145 min (median error 3.17 min). No flag.

![O − C of HD 3167 c](figures/HD_3167_c_oc.svg)

![HD 3167 c folded, TESS](figures/HD_3167_c_tess_fold.svg)

![HD 3167 c folded, K2](figures/HD_3167_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 3167 b, HD 3167 c subtracted; 14,596 points over 24.1916 d, white noise 516.1 ppm; periods 0.5 to 12.096 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.6543 d | 270.3 | 0.575 | 4.834 | 7 | candidate |
| 0.7029025 d | 241.1 | 0.182 | 4.794 | 27 | candidate |
| 9.039884 d | 284.4 | 1.02 | 4.483 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 0.5497268 d | 187.4 | 0.191 | 4.47 | 37 | candidate |
| 6.490846 d | 313.4 | 0.842 | 4.46 | 3 | alias (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 3167 b, HD 3167 c subtracted; 3,367 points over 78.6211 d, white noise 52.33 ppm; periods 0.5 to 39.311 d; the periodogram's noise floor is SNR 6.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.35119 d | 1356 | 2.4 | 31.26 | 1 | residue (1 transit with data) |
| 39.02736 d | 1390 | 1.82 | 30.37 | 1 |  (1 transit with data) |
| 38.56067 d | 1324 | 1.81 | 30.25 | 1 |  (1 transit with data) |
| 37.55789 d | 1300 | 1.95 | 30.09 | 1 | residue (1 transit with data; odd/even depths differ by 16.7σ (157 and 1357 ppm): an eclipsing binary at 75.1158 d?) |
| 31.63996 d | 688.5 | 1.96 | 27.3 | 3 | residue (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 247.3; odd/even depths differ by 17.3σ; odd/even depths differ by 18.0σ (1358 and 374 ppm): an eclipsing binary at 63.2799 d?) |

![Periodogram, K2](figures/residual_k2.svg)

