# HATS-31

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9385460 | 2 | 2 min | 32,550 | 2460041 to 2461125 |

## HATS-31 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 15 | 3.88 | 0.08169 +0.00124 −0.00147 | 85.08 +1.95 −1.48 | 0.490 +0.100 −0.170 | 5.68 +0.45 −0.38 | 4.410 +0.070 −0.060 | 6673 +204 −238 | ok, 15 windows |

**All missions on one line:** 15 times over 3.0 yr; T0 2460584.673308 ± 0.000727, P 3.37794016 ± 4.6e-6 d; χ²ᵣ 0.8463, scatter 3.793 min (median error 3.88 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3841 ± 21400 ms/yr (ΔBIC 2.676).

![O − C of HATS-31 b](figures/HATS-31_b_oc.svg)

![HATS-31 b folded, TESS](figures/HATS-31_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-31 b subtracted; 32,399 points over 1083.98 d, white noise 4295 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 3.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6185875 d | 332.7 | 5.13 | 6.434 | 77 | alias |
| 1.242752 d | 706.1 | 1.87 | 6.425 | 37 | candidate |
| 2.485507 d | 937.7 | 1.82 | 5.856 | 18 | unstable |
| 10.52169 d | 2103 | 1.22 | 5.582 | 5 | candidate (single event: one transit carries 57% of the SNR²) |
| 4.031295 d | 1215 | 1.5 | 5.357 | 11 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

