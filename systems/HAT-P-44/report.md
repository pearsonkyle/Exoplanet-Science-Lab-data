# HAT-P-44

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 168699373 | 6 | 30 min, 2 min | 59,718 | 2458739 to 2460424 |

## HAT-P-44 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | 25 | 1.3 | 0.13378 +0.00138 −0.00123 | 88.94 +0.66 −0.64 | 0.205 +0.112 −0.127 | 11.46 +0.19 −0.31 | 3.076 +0.022 −0.020 | 17896 +370 −329 | ok, 25 windows |

**All missions on one line:** 25 times over 4.6 yr; T0 2459619.623743 ± 0.000249, P 4.30119253 ± 1.9e-6 d; χ²ᵣ 1.771, scatter 1.859 min (median error 1.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -94.21 ± 236 ms/yr (ΔBIC 2.936).

![O − C of HAT-P-44 b](figures/HAT-P-44_b_oc.svg)

![HAT-P-44 b folded, TESS](figures/HAT-P-44_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-44 b subtracted; 59,434 points over 1684.84 d, white noise 4188 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.36725 d | 2427 | 1.13 | 6.374 | 5 | candidate |
| 40.71792 d | 1755 | 2.84 | 5.915 | 3 | alias |
| 5.18936 d | 1299 | 0.761 | 5.451 | 15 | unstable |
| 8.554028 d | 1349 | 0.83 | 5.38 | 12 | alias |
| 7.121257 d | 1498 | 0.919 | 5.183 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

