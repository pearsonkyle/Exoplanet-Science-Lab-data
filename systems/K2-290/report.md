# K2-290

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 70803960 | 1 | 2 min | 12,579 | 2460775 to 2460800 |
| K2 | ktwo249624646 | 1 | 29 min | 3,897 | 2457989 to 2458077 |

## K2-290 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.89) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 9 | 5.72 | 0.02019 +0.00036 −0.00042 | 88.53 +0.88 −0.61 | 0.340 +0.115 −0.198 | 13.21 +0.61 −0.67 | 5.125 +0.068 −0.071 | 408 +15 −17 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.89; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 0.2 yr; T0 2458031.619657 ± 0.002150, P 9.21053892 ± 8.5e-4 d; χ²ᵣ 3.027, scatter 7.307 min (median error 5.72 min). No flag.

![O − C of K2-290 b](figures/K2-290_b_oc.svg)

![K2-290 b folded, K2](figures/K2-290_b_k2_fold.svg)

## K2-290 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 2.1 | 0.06860 +0.00105 −0.00109 | 89.14 +0.13 −0.12 | 0.597 +0.053 −0.064 | 39.75 +2.14 −1.91 | 8.218 +0.119 −0.111 | 4706 +145 −149 | ok, 1 window |
| K2 | 2 | 2 | 0.64 | 0.06901 +0.00058 −0.00056 | 89.27 +0.09 −0.08 | 0.530 +0.042 −0.052 | 41.79 +1.38 −1.26 | 8.212 +0.037 −0.039 | 4763 +80 −78 | ok, 2 windows |

**All missions on one line:** 3 times over 7.5 yr; T0 2458115.907519 ± 0.000265, P 48.36777220 ± 2.6e-5 d; χ²ᵣ 0.6404, scatter 0.275 min (median error 0.64 min). No flag.

![O − C of K2-290 c](figures/K2-290_c_oc.svg)

![K2-290 c folded, TESS](figures/K2-290_c_tess_fold.svg)

![K2-290 c folded, K2](figures/K2-290_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-290 b, K2-290 c subtracted; 12,505 points over 24.2441 d, white noise 1369 ppm; periods 0.5 to 11.646 d; the periodogram's noise floor is SNR 2.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.37846 d | 900.6 | 0.948 | 4.839 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 0.7170706 d | 542.7 | 0.326 | 4.726 | 23 | candidate |
| 4.193148 d | 692.4 | 1.04 | 4.514 | 4 | alias (single event: one transit carries 67% of the SNR²) |
| 0.9495138 d | 455.4 | 0.645 | 4.506 | 15 | alias |
| 1.132908 d | 317.8 | 1.17 | 4.448 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-290 b, K2-290 c subtracted; 3,838 points over 87.7752 d, white noise 61.81 ppm; periods 0.5 to 43.888 d; the periodogram's noise floor is SNR 3.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.274 d | 319.3 | 1.7 | 8.814 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 25.92804 d | 255.4 | 1.94 | 7.191 | 2 | alias (single event: one transit carries 79% of the SNR²; odd/even depths differ by 3.2σ (400 and 161 ppm): an eclipsing binary at 51.8561 d?) |
| 32.57761 d | 118.6 | 5.51 | 6.558 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 7.755889 d | 92.41 | 1.64 | 5.487 | 8 | alias |
| 4.678542 d | 45.54 | 4.33 | 5.329 | 19 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

