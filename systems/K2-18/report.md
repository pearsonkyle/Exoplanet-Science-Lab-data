# K2-18

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 388804061 | 3 | 2 min | 47,992 | 2459527 to 2460286 |
| K2 | ktwo201912552 | 1 | 29 min | 3,372 | 2456810 to 2456890 |

## K2-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 4.14 | 0.05577 +0.00264 −0.00246 | 89.42 +0.11 −0.11 | 0.751 +0.058 −0.077 | 75.92 +8.48 −7.20 | 2.459 +0.112 −0.099 | 3111 +301 −269 | ok, 2 windows |
| K2 | 2 | 2 | 4.21 | 0.05130 +0.00195 −0.00171 | 89.56 +0.17 −0.14 | 0.575 +0.108 −0.177 | 76.51 +8.85 −7.87 | 2.905 +0.093 −0.096 | 2632 +203 −172 | ok, 2 windows |

**All missions on one line:** 4 times over 7.5 yr; T0 2457989.071842 ± 0.001910, P 32.93993364 ± 4.7e-5 d; χ²ᵣ 3.117, scatter 4.802 min (median error 4.14 min). No flag.

![O − C of K2-18 b](figures/K2-18_b_oc.svg)

![K2-18 b folded, TESS](figures/K2-18_b_tess_fold.svg)

![K2-18 b folded, K2](figures/K2-18_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-18 b subtracted; 47,833 points over 759.03 d, white noise 2216 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.55851 d | 1020 | 1.25 | 6.091 | 6 | candidate |
| 1.400593 d | 820.7 | 0.23 | 6.066 | 49 | candidate |
| 3.06826 d | 942.9 | 0.382 | 5.935 | 22 | candidate |
| 4.336236 d | 466.5 | 2.11 | 5.807 | 15 | candidate |
| 8.672686 d | 741.9 | 1.56 | 5.751 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-18 b subtracted; 3,277 points over 79.8883 d, white noise 151.2 ppm; periods 0.5 to 39.944 d; the periodogram's noise floor is SNR 3.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.34014 d | 755.8 | 4.03 | 10.62 | 2 | residue (single event: one transit carries 86% of the SNR²) |
| 21.92026 d | 601.1 | 3.92 | 10.04 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 2, 3.1σ; another planet's transit or a gap's edge?)) |
| 17.25539 d | 1203 | 0.571 | 9.609 | 0 | threshold (0 transits with data) |
| 21.2422 d | 920.1 | 3.24 | 9.549 | 1 |  (1 transit with data) |
| 25.00222 d | 734.5 | 3.07 | 8.721 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

