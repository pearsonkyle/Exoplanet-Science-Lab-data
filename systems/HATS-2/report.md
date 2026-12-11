# HATS-2

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 413376180 | 4 | 2 min | 61,969 | 2458572 to 2461125 |

## HATS-2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | 65 | 1.27 | 0.13056 +0.00095 −0.00077 | 88.83 +0.83 −0.98 | 0.118 +0.094 −0.083 | 5.73 +0.05 −0.08 | 2.041 +0.011 −0.010 | 17045 +249 −201 | ok, 65 windows |

**All missions on one line:** 65 times over 7.0 yr; T0 2459801.680169 ± 0.000117, P 1.35413344 ± 1.8e-7 d; χ²ᵣ 1.142, scatter 1.664 min (median error 1.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4.317 ± 13.9 ms/yr (ΔBIC 4.064).

![O − C of HATS-2 b](figures/HATS-2_b_oc.svg)

![HATS-2 b folded, TESS](figures/HATS-2_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-2 b subtracted; 61,735 points over 2553.34 d, white noise 5009 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 5.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.6239 d | 1236 | 4.31 | 6.112 | 6 | candidate |
| 34.47762 d | 2224 | 2.62 | 5.888 | 3 | candidate |
| 14.89553 d | 1118 | 3.64 | 5.883 | 8 | candidate |
| 38.33237 d | 1574 | 4.27 | 5.501 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 19.73745 d | 2421 | 1.44 | 5.427 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

