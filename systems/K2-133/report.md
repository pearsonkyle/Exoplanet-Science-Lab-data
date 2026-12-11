# K2-133

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 150096001 | 4 | 2 min | 61,952 | 2459474 to 2460259 |
| K2 | ktwo247887989 | 1 | 29 min | 3,418 | 2457821 to 2457901 |

## K2-133 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| K2 | 22 | folded (SNR 19.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 26 transits folded at one period: T0 2457861.24399 ± 0.00108, P 3.0715336 ± 0.000143 d, 754 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-133 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 6.01) | — | — | — | — | — | — | — | not run |
| K2 | 15 | 13 | 4.31 | 0.03200 +0.00080 −0.00094 | 88.26 +0.26 −0.23 | 0.630 +0.053 −0.070 | 20.69 +1.06 −1.04 | 1.474 +0.050 −0.051 | 1024 +52 −59 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.01; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 0.2 yr; T0 2457857.843667 ± 0.000749, P 4.86805728 ± 1.7e-4 d; χ²ᵣ 0.2487, scatter 2.007 min (median error 4.31 min). No flag.

No period stands out in the O − C.

![O − C of K2-133 c](figures/K2-133_c_oc.svg)

![K2-133 c folded, K2](figures/K2-133_c_k2_fold.svg)

## K2-133 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 7.83) | — | 0.04214 +0.00301 −0.00306 | 89.42 +0.36 −0.37 | 0.360 +0.214 −0.220 | 35.30 +1.70 −1.62 | 2.299 +0.161 −0.210 | 1776 +263 −248 | ok, 7 windows |
| K2 | 7 | 7 | 3.48 | 0.04189 +0.00090 −0.00084 | 89.63 +0.25 −0.26 | 0.229 +0.140 −0.154 | 35.30 +1.07 −1.38 | 2.415 +0.052 −0.051 | 1755 +76 −70 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 10 transits folded at one period: T0 2459865.76861 ± 0.00272, P 11.0251154 ± 0.000132 d, 1790 ppm in the fold.

**All missions on one line:** 7 times over 0.2 yr; T0 2457848.220640 ± 0.001610, P 11.02467179 ± 1.1e-3 d; χ²ᵣ 3.698, scatter 20.63 min (median error 3.48 min). No flag.

![O − C of K2-133 d](figures/K2-133_d_oc.svg)

![K2-133 d folded, TESS](figures/K2-133_d_tess_fold.svg)

![K2-133 d folded, K2](figures/K2-133_d_k2_fold.svg)

## K2-133 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 4.61 | 0.03497 +0.00365 −0.00318 | 89.16 +0.05 −0.05 | 0.928 +0.020 −0.024 | 63.45 +3.26 −2.95 | 1.458 +0.125 −0.110 | 1223 +269 −212 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-133 e folded, K2](figures/K2-133_e_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-133 b, K2-133 c, K2-133 d, K2-133 e subtracted; 61,724 points over 785.143 d, white noise 4197 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6432822 d | 874.7 | 0.268 | 6.045 | 133 | candidate |
| 2.298844 d | 962.9 | 0.777 | 5.981 | 37 | alias |
| 4.599055 d | 1793 | 0.348 | 5.723 | 22 | alias |
| 1.286896 d | 1028 | 0.317 | 5.482 | 67 | candidate |
| 5.748995 d | 1368 | 0.793 | 5.474 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-133 b, K2-133 c, K2-133 d, K2-133 e subtracted; 3,328 points over 80.4398 d, white noise 164.8 ppm; periods 0.5 to 40.22 d; the periodogram's noise floor is SNR 5.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.74751 d | 1646 | 2.28 | 21.51 | 3 | residue (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 1, -11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.9σ (1330 and 2085 ppm): an eclipsing binary at 49.4950 d?) |
| 18.60898 d | 1583 | 2.05 | 19.58 | 3 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 1, -11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (1397 and 1931 ppm): an eclipsing binary at 37.2180 d?) |
| 27.57869 d | 3089 | 2.25 | 19.13 | 1 |  (1 transit with data) |
| 28.06951 d | 3086 | 2.26 | 19.11 | 1 |  (1 transit with data) |
| 28.65711 d | 3885 | 0.686 | 18.58 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

