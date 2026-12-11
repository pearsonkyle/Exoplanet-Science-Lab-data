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

**K2:** K2-84 b, K2-84 c subtracted; 3,090 points over 70.7142 d, white noise 130 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.676 d | 2169 | 1.74 | 20.3 | 1 | threshold (1 transit with data) |
| 31.12263 d | 1510 | 1.25 | 19.34 | 2 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 1, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.4σ) |
| 3.112565 d | 2413 | 0.126 | 18.6 | 0 |  (0 transits with data) |
| 0.5108096 d | 150200000000 | 0.35 | 14.93 | 0 | alias (0 transits with data) |
| 0.7151455 d | 161600 | 0.324 | 14.93 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

