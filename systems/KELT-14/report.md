# KELT-14

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 134537478 | 6 | 2 min | 100,676 | 2458492 to 2460718 |

## KELT-14 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | 82 | 0.724 | 0.11076 +0.00055 −0.00062 | 78.77 +0.16 −0.18 | 0.847 +0.006 −0.005 | 4.35 +0.03 −0.04 | 2.208 +0.008 −0.008 | 12267 +122 −138 | ok, 82 windows |

**All missions on one line:** 82 times over 6.1 yr; T0 2459745.030758 ± 0.000056, P 1.71005314 ± 1.2e-7 d; χ²ᵣ 0.7137, scatter 0.6234 min (median error 0.724 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4.485 ± 12.1 ms/yr (ΔBIC 4.268).

![O − C of KELT-14 b](figures/KELT-14_b_oc.svg)

![KELT-14 b folded, TESS](figures/KELT-14_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-14 b subtracted; 100,278 points over 2226.25 d, white noise 1231 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.30516 d | 342.7 | 5.03 | 6.298 | 6 | candidate |
| 39.69761 d | 295.3 | 6.15 | 5.859 | 5 | candidate |
| 9.273619 d | 481.4 | 0.61 | 5.446 | 15 | candidate |
| 4.084546 d | 298.8 | 0.672 | 5.259 | 33 | alias |
| 17.22461 d | 183.5 | 6.63 | 5.162 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

