# K2-32

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo205071984 | 1 | 29 min | 2,275 | 2456894 to 2456967 |

## K2-32 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 4 | 4 | 1.1 | 0.05680 +0.00074 −0.00081 | 88.88 +0.23 −0.20 | 0.397 +0.060 −0.073 | 19.97 +0.50 −0.51 | 3.435 +0.041 −0.036 | 3227 +85 −92 | ok, 4 windows |

**All missions on one line:** 4 times over 0.1 yr; T0 2456918.910108 ± 0.000410, P 8.99186354 ± 3.7e-4 d; χ²ᵣ 0.7055, scatter 0.6494 min (median error 1.1 min). No flag.

![O − C of K2-32 b](figures/K2-32_b_oc.svg)

![K2-32 b folded, K2](figures/K2-32_b_k2_fold.svg)

## K2-32 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 6.12 | 0.03667 +0.00113 −0.00136 | 89.22 +0.16 −0.14 | 0.463 +0.081 −0.089 | 34.71 +0.90 −0.83 | 4.166 +0.157 −0.165 | 1345 +84 −98 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![K2-32 c folded, K2](figures/K2-32_c_k2_fold.svg)

## K2-32 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 3.75 | 0.03810 +0.00093 −0.00094 | 89.42 +0.12 −0.08 | 0.466 +0.056 −0.085 | 46.28 +1.15 −1.16 | 4.894 +0.137 −0.143 | 1452 +72 −71 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![K2-32 d folded, K2](figures/K2-32_d_k2_fold.svg)

## K2-32 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 12 | folded (SNR 10.3) | — | 0.02104 +0.00067 −0.00067 | 87.14 +0.21 −0.22 | 0.613 +0.032 −0.032 | 12.29 +0.29 −0.29 | 2.220 +0.029 −0.037 | 442 +29 −28 | ok, 7 windows |

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2456924.96771 ± 0.00189, P 4.3603707 ± 0.000439 d, 290 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-32 e folded, K2](figures/K2-32_e_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-32 b, K2-32 c, K2-32 d, K2-32 e, TOI-7470.01 subtracted; 2,090 points over 65.1366 d, white noise 282.1 ppm; periods 0.5 to 27.819 d; the periodogram's noise floor is SNR 7.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.59021 d | 1649 | 1.79 | 25.91 | 2 | unstable (single event: one transit carries 56% of the SNR²) |
| 20.39803 d | 1319 | 3.29 | 22.99 | 1 |  (1 transit with data) |
| 26.07879 d | 1389 | 2.88 | 22.97 | 1 |  (1 transit with data; odd/even depths differ by 11.5σ (250 and 1407 ppm): an eclipsing binary at 52.1576 d?) |
| 24.05922 d | 1452 | 2.4 | 21.99 | 1 |  (1 transit with data; odd/even depths differ by 12.7σ (118 and 1457 ppm): an eclipsing binary at 48.1184 d?) |
| 19.642 d | 1475 | 2.24 | 21.99 | 1 |  (1 transit with data; odd/even depths differ by 12.4σ (34 and 1478 ppm): an eclipsing binary at 39.2840 d?) |

![Periodogram, K2](figures/residual_k2.svg)

