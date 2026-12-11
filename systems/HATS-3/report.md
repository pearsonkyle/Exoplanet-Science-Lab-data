# HATS-3

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 336732616 | 2 | 2 min | 33,653 | 2458325 to 2460828 |

## HATS-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | 13 | 1.34 | 0.09717 +0.00068 −0.00071 | 86.36 +0.36 −0.31 | 0.478 +0.033 −0.039 | 7.55 +0.14 −0.15 | 3.565 +0.021 −0.019 | 9442 +133 −137 | ok, 13 windows |

**All missions on one line:** 13 times over 6.8 yr; T0 2459388.060632 ± 0.000263, P 3.54785376 ± 7.6e-7 d; χ²ᵣ 0.9866, scatter 1.277 min (median error 1.34 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3624 ± 3150 ms/yr (ΔBIC 1.245).

![O − C of HATS-3 b](figures/HATS-3_b_oc.svg)

![HATS-3 b folded, TESS](figures/HATS-3_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-3 b subtracted; 33,385 points over 2502.91 d, white noise 2361 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.05814 d | 843.1 | 2.67 | 6.084 | 5 | candidate |
| 3.004958 d | 453 | 2.31 | 5.529 | 17 | unstable |
| 1.155655 d | 428.3 | 0.92 | 5.228 | 42 | candidate |
| 1.713468 d | 518.5 | 0.887 | 5.146 | 29 | candidate |
| 5.548449 d | 336.4 | 6.14 | 5.056 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

