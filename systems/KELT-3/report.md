# KELT-3

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 67666096 | 2 | 2 min | 32,836 | 2458870 to 2459636 |

## KELT-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 17 | 0.52 | 0.09529 +0.00029 −0.00033 | 83.19 +0.18 −0.17 | 0.675 +0.009 −0.011 | 5.69 +0.06 −0.06 | 3.168 +0.009 −0.010 | 9080 +56 −62 | ok, 17 windows |

**All missions on one line:** 17 times over 2.1 yr; T0 2459259.438938 ± 0.000109, P 2.70339014 ± 8.0e-7 d; χ²ᵣ 1.593, scatter 0.6231 min (median error 0.52 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4075 ± 3050 ms/yr (ΔBIC -0.005265).

![O − C of KELT-3 b](figures/KELT-3_b_oc.svg)

![KELT-3 b folded, TESS](figures/KELT-3_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-3 b subtracted; 32,720 points over 765.512 d, white noise 771.6 ppm; periods 0.5 to 34.427 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.6693 d | 366.6 | 5.19 | 6.216 | 3 | candidate |
| 15.28052 d | 364.1 | 4.78 | 5.928 | 3 | alias (single event: one transit carries 50% of the SNR²) |
| 3.159079 d | 259.4 | 1.27 | 5.3 | 13 | alias |
| 6.46645 d | 228.9 | 2.97 | 4.562 | 7 | candidate (single event: one transit carries 57% of the SNR²) |
| 11.23719 d | 304.4 | 2.76 | 4.559 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

