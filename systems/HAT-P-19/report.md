# HAT-P-19

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267650535 | 3 | 30 min, 2 min | 33,635 | 2458765 to 2460610 |

## HAT-P-19 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 16 | 0.921 | 0.13551 +0.00129 −0.00139 | 88.85 +0.29 −0.27 | 0.281 +0.060 −0.070 | 13.08 +0.21 −0.21 | 2.759 +0.016 −0.016 | 18363 +352 −375 | ok, 16 windows |

**All missions on one line:** 16 times over 5.0 yr; T0 2459954.189093 ± 0.000188, P 4.00878223 ± 1.3e-6 d; χ²ᵣ 1.314, scatter 1.111 min (median error 0.921 min). No flag.

No period stands out in the O − C.

Period change (not significant): 229.2 ± 121 ms/yr (ΔBIC -1.907).

![O − C of HAT-P-19 b](figures/HAT-P-19_b_oc.svg)

![HAT-P-19 b folded, TESS](figures/HAT-P-19_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-19 b subtracted; 33,473 points over 1845.58 d, white noise 3017 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.488384 d | 939.3 | 1.14 | 6.473 | 15 | unstable |
| 0.9307664 d | 419.7 | 1.46 | 6.377 | 65 | candidate |
| 3.343973 d | 1007 | 0.752 | 5.785 | 14 | unstable |
| 6.483432 d | 1048 | 1.41 | 5.699 | 8 | candidate |
| 2.938193 d | 807.2 | 1.01 | 5.608 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

