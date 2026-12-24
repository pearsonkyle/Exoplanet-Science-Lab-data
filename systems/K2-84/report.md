# K2-84

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 434133930 | 5 | 2 min | 73,573 | 2459448 to 2460259 |
| K2 | ktwo210577548 | 1 | 29 min | 3,155 | 2457062 to 2457133 |

## K2-84 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 5.44) | — | — | — | — | — | — | — | not run |
| K2 | 11 | 11 | 4.96 | 0.02689 +0.00090 −0.00080 | 88.49 +0.97 −0.93 | 0.416 +0.180 −0.257 | 15.78 +1.25 −1.79 | 2.922 +0.074 −0.070 | 723 +49 −42 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.44; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 0.2 yr; T0 2457097.107122 ± 0.001480, P 6.42222302 ± 4.6e-4 d; χ²ᵣ 2.238, scatter 9.247 min (median error 4.96 min). No flag.

No period stands out in the O − C.

![O − C of K2-84 b](figures/K2-84_b_oc.svg)

![K2-84 b folded, K2](figures/K2-84_b_k2_fold.svg)

## K2-84 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.22) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 5.24 | 0.02715 +0.00128 −0.00120 | 89.28 +0.37 −0.32 | 0.540 +0.142 −0.254 | 42.87 +5.43 −5.03 | 4.334 +0.164 −0.160 | 737 +71 −64 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.22; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.2 yr; T0 2457096.470413 ± 0.011400, P 27.87221539 ± 1.5e-2 d; χ²ᵣ 14.8, scatter 25.29 min (median error 5.24 min). No flag.

![O − C of K2-84 c](figures/K2-84_c_oc.svg)

![K2-84 c folded, K2](figures/K2-84_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-84 b, K2-84 c subtracted; 73,296 points over 811.663 d, white noise 4710 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.51593 d | 2598 | 0.687 | 6.145 | 8 | candidate |
| 1.512851 d | 879.4 | 0.609 | 5.904 | 71 | candidate |
| 3.783828 d | 1254 | 0.669 | 5.579 | 28 | candidate |
| 2.993453 d | 1041 | 0.761 | 5.399 | 34 | candidate |
| 0.9832632 d | 572.2 | 0.792 | 5.333 | 106 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-84 b, K2-84 c subtracted; 3,090 points over 70.7142 d, white noise 129.7 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 5.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.5193 d | 3076 | 1.06 | 13.87 | 0 | threshold (0 transits with data) |
| 4.787656 d | 510.8 | 0.608 | 11.48 | 0 |  (0 transits with data) |
| 3.890744 d | 456.6 | 0.675 | 11.48 | 0 |  (0 transits with data) |
| 5.402815 d | 362.4 | 1.82 | 10.64 | 11 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 35.4; odd/even depths differ by 4.9σ; odd/even depths differ by 5.5σ (116 and 505 ppm): an eclipsing binary at 10.8056 d?) |
| 5.187688 d | 281.4 | 2.29 | 9.426 | 11 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 37.5; odd/even depths differ by 3.0σ; odd/even depths differ by 4.6σ (143 and 418 ppm): an eclipsing binary at 10.3754 d?) |

![Periodogram, K2](figures/residual_k2.svg)
