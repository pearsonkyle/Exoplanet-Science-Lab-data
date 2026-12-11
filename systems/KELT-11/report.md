# KELT-11

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 55092869 | 4 | 2 min | 68,311 | 2458544 to 2461100 |

## KELT-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 1.02 | 0.04650 +0.00022 −0.00020 | 85.09 +0.49 −0.42 | 0.423 +0.029 −0.036 | 4.94 +0.08 −0.07 | 7.085 +0.015 −0.015 | 2162 +21 −19 | ok, 22 windows |

**All missions on one line:** 22 times over 7.0 yr; T0 2460183.068388 ± 0.000175, P 4.73620623 ± 8.7e-7 d; χ²ᵣ 1.321, scatter 1.112 min (median error 1.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 21.87 ± 81.3 ms/yr (ΔBIC 2.995).

![O − C of KELT-11 b](figures/KELT-11_b_oc.svg)

![KELT-11 b folded, TESS](figures/KELT-11_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-11 b subtracted; 68,008 points over 2555.17 d, white noise 287.9 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.21154 d | 222.8 | 5.07 | 6.983 | 4 | candidate |
| 26.14616 d | 179 | 8.38 | 6.783 | 4 | candidate |
| 36.6016 d | 189.8 | 9.11 | 6.512 | 3 | candidate |
| 23.3065 d | 206.9 | 3.34 | 6.317 | 5 | candidate |
| 46.6109 d | 284.3 | 4.68 | 6.255 | 2 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

