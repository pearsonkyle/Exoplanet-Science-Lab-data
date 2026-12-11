# HATS-12

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 11270200 | 1 | 2 min | 15,305 | 2460804 to 2460828 |
| K2 | ktwo218131080 | 1 | 29 min | 3,230 | 2457302 to 2457383 |

## HATS-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 7.63 | 0.06840 +0.00147 −0.00158 | 89.50 +0.35 −0.53 | 0.055 +0.058 −0.038 | 6.19 +0.09 −0.08 | 4.152 +0.052 −0.062 | 4678 +203 −213 | ok, 7 windows |
| K2 | 22 | 21 | 1.83 | 0.06254 +0.00016 −0.00017 | 89.81 +0.13 −0.19 | 0.020 +0.019 −0.013 | 5.87 +0.01 −0.01 | 4.369 +0.004 −0.006 | 3911 +20 −22 | ok, 21 windows |

**All missions on one line:** 28 times over 9.7 yr; T0 2457405.522573 ± 0.000260, P 3.14283015 ± 1.9e-6 d; χ²ᵣ 1.524, scatter 4.077 min (median error 1.97 min). No flag.

No period stands out in the O − C.

Period change (not significant): 476 ± 708 ms/yr (ΔBIC 2.642).

![O − C of HATS-12 b](figures/HATS-12_b_oc.svg)

![HATS-12 b folded, TESS](figures/HATS-12_b_tess_fold.svg)

![HATS-12 b folded, K2](figures/HATS-12_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-12 b subtracted; 15,235 points over 24.8921 d, white noise 4911 ppm; periods 0.5 to 12.446 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.069694 d | 2485 | 1.59 | 5.236 | 3 | candidate |
| 5.792523 d | 2414 | 1.21 | 5.136 | 4 | candidate |
| 0.5956751 d | 1583 | 0.303 | 5.104 | 35 | candidate |
| 0.8583397 d | 1050 | 0.961 | 5.087 | 25 | candidate |
| 1.93264 d | 1374 | 1.28 | 4.952 | 11 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HATS-12 b subtracted; 3,092 points over 81.012 d, white noise 147.2 ppm; periods 0.5 to 40.506 d; the periodogram's noise floor is SNR 11.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.45098 d | 6901 | 4.95 | 58.84 | 1 | threshold (1 transit with data) |
| 39.9593 d | 6893 | 5.01 | 58.8 | 1 | alias (1 transit with data; odd/even depths differ by 35.9σ (-3 and 6869 ppm): an eclipsing binary at 79.9186 d?) |
| 40.42791 d | 7087 | 4.45 | 57.56 | 1 | alias (1 transit with data) |
| 28.64041 d | 7252 | 4.33 | 57.35 | 1 | alias (1 transit with data; odd/even depths differ by 37.0σ (93 and 7360 ppm): an eclipsing binary at 57.2808 d?) |
| 39.23171 d | 7154 | 3.78 | 56.28 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

