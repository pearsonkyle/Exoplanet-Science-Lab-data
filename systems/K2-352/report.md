# K2-352

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 86130229 | 5 | 2 min, 3 min | 64,479 | 2459500 to 2461063 |
| K2 | ktwo251319382 | 1 | 29 min | 3,400 | 2458096 to 2458175 |

## K2-352 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| K2 | 21 | not recovered (fold SNR 5.35) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.35; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-352 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 6.61) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 8 | 12.7 | 0.02005 +0.00060 −0.00056 | 89.07 +0.51 −0.37 | 0.292 +0.111 −0.158 | 18.02 +0.41 −0.46 | 3.409 +0.090 −0.106 | 402 +24 −22 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 0.2 yr; T0 2458115.191131 ± 0.003980, P 8.23164567 ± 2.5e-3 d; χ²ᵣ 3.27, scatter 29.96 min (median error 12.7 min). No flag.

![O − C of K2-352 c](figures/K2-352_c_oc.svg)

![K2-352 c folded, K2](figures/K2-352_c_k2_fold.svg)

## K2-352 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 6.14) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 4 | 7.45 | 0.02227 +0.00077 −0.00074 | 89.40 +0.36 −0.27 | 0.277 +0.121 −0.166 | 26.68 +0.64 −0.62 | 4.177 +0.119 −0.138 | 496 +35 −33 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.14; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2458118.493428 ± 0.005580, P 14.87115962 ± 6.8e-3 d; χ²ᵣ 5.735, scatter 30.06 min (median error 7.45 min). No flag.

![O − C of K2-352 d](figures/K2-352_d_oc.svg)

![K2-352 d folded, K2](figures/K2-352_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-352 b, K2-352 c, K2-352 d subtracted; 64,232 points over 1562.37 d, white noise 1504 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.818832 d | 383.4 | 0.978 | 5.397 | 20 | candidate |
| 11.56843 d | 569.5 | 1.07 | 5.252 | 8 | candidate |
| 1.679468 d | 336.9 | 0.405 | 4.974 | 53 | candidate |
| 3.53156 d | 404.8 | 0.61 | 4.95 | 24 | unstable |
| 10.15286 d | 543.3 | 0.868 | 4.855 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-352 b, K2-352 c, K2-352 d subtracted; 3,281 points over 79.4532 d, white noise 81.24 ppm; periods 0.5 to 39.727 d; the periodogram's noise floor is SNR 10.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.18921 d | 5175 | 1.74 | 42.55 | 1 | threshold (1 transit with data) |
| 31.07362 d | 5174 | 1.75 | 42.44 | 1 | alias (1 transit with data; secondary eclipse at phase 0.697, 25% of the transit's depth (SNR 15.9): a companion that bright is a star (eclipsing binary)) |
| 34.94881 d | 5124 | 1.82 | 42.19 | 1 | alias (1 transit with data; secondary eclipse at phase 0.848, 29% of the transit's depth (SNR 16.4): a companion that bright is a star (eclipsing binary)) |
| 20.22559 d | 3131 | 1.18 | 38.16 | 1 | alias (1 transit with data) |
| 33.03692 d | 3899 | 1.39 | 37.72 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

