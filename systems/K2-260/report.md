# K2-260

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293612446 | 5 | 30 min, 2 min | 78,201 | 2458438 to 2461046 |
| K2 | ktwo246911830 | 1 | 29 min | 3,429 | 2457821 to 2457901 |

## K2-260 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | 40 | 2.5 | 0.09467 +0.00065 −0.00063 | 88.66 +0.95 −1.12 | 0.135 +0.108 −0.096 | 5.49 +0.05 −0.10 | 4.202 +0.023 −0.022 | 8963 +124 −119 | ok, 40 windows |
| K2 | 29 | 29 | 0.685 | 0.09690 +0.00053 −0.00047 | 87.84 +1.25 −0.98 | 0.216 +0.091 −0.123 | 5.46 +0.10 −0.12 | 4.187 +0.016 −0.014 | 9390 +104 −90 | ok, 29 windows |

**All missions on one line:** 69 times over 8.8 yr; T0 2458051.887222 ± 0.000116, P 2.62669660 ± 4.7e-7 d; χ²ᵣ 2.138, scatter 2.485 min (median error 2.07 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9.924 ± 41.8 ms/yr (ΔBIC 4.114).

![O − C of K2-260 b](figures/K2-260_b_oc.svg)

![K2-260 b folded, TESS](figures/K2-260_b_tess_fold.svg)

![K2-260 b folded, K2](figures/K2-260_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-260 b subtracted; 77,844 points over 2607.84 d, white noise 4048 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 38.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9578588 d | 351.4 | 3.31 | 5.529 | 141 | candidate (inconsistent depths: χ²/dof 1.9) |
| 0.5550028 d | 328.8 | 1.3 | 4.675 | 215 | alias (inconsistent depths: χ²/dof 2.2) |
| 0.7785211 d | 237.4 | 3.79 | 4.401 | 174 | candidate (inconsistent depths: χ²/dof 1.6) |
| 0.5033208 d | 219.7 | 2.17 | 3.939 | 266 |  (inconsistent depths: χ²/dof 1.8) |
| 0.7284372 d | 265.4 | 2.14 | 3.91 | 183 |  |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-260 b subtracted; 3,342 points over 79.541 d, white noise 130.8 ppm; periods 0.5 to 39.77 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.63097 d | 7034 | 0.366 | 25.04 | 0 |  (0 transits with data) |
| 20.96014 d | 4062 | 0.454 | 19.52 | 0 |  (0 transits with data) |
| 39.2339 d | 7394 | 3.49 | 18 | 1 | residue (1 transit with data) |
| 35.51006 d | 6958 | 1.85 | 17.97 | 0 | alias (0 transits with data) |
| 37.23899 d | 7138 | 3.13 | 15.92 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

