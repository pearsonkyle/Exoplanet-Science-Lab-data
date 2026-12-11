# KELT-18

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293687315 | 8 | 30 min, 2 min | 68,297 | 2458711 to 2460424 |

## KELT-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | 51 | 0.794 | 0.08451 +0.00017 −0.00017 | 89.22 +0.54 −0.71 | 0.070 +0.063 −0.049 | 5.17 +0.01 −0.03 | 4.625 +0.008 −0.008 | 7143 +29 −29 | ok, 51 windows |

**All missions on one line:** 51 times over 4.7 yr; T0 2459690.555506 ± 0.000099, P 2.87169981 ± 4.8e-7 d; χ²ᵣ 1.476, scatter 1.407 min (median error 0.794 min). No flag.

No period stands out in the O − C.

Period change (not significant): 73.68 ± 62.5 ms/yr (ΔBIC 1.879).

![O − C of KELT-18 b](figures/KELT-18_b_oc.svg)

![KELT-18 b folded, TESS](figures/KELT-18_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-18 b subtracted; 67,845 points over 1712.1 d, white noise 918.4 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.83123 d | 635 | 11.9 | 8.249 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 78.33889 d | 880.5 | 5.57 | 8.091 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 70.505 d | 880.7 | 5.57 | 8.091 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 82.94706 d | 881.1 | 5.57 | 8.087 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 66.50094 d | 387.6 | 15.3 | 7.888 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

