# KELT-4 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 165297570 | 1 | 2 min | 15,567 | 2459610 to 2459636 |

## KELT-4 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 0.461 | 0.10769 +0.00039 −0.00040 | 83.91 +0.17 −0.19 | 0.650 +0.012 −0.011 | 6.14 +0.06 −0.07 | 3.370 +0.014 −0.014 | 11597 +85 −86 | ok, 7 windows |

**All missions on one line:** 7 times over 0.1 yr; T0 2459622.348660 ± 0.000123, P 2.98956401 ± 4.3e-5 d; χ²ᵣ 0.8634, scatter 0.3607 min (median error 0.461 min). No flag.

![O − C of KELT-4 A b](figures/KELT-4_A_b_oc.svg)

![KELT-4 A b folded, TESS](figures/KELT-4_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-4 A b subtracted; 15,520 points over 26.0892 d, white noise 878.1 ppm; periods 0.5 to 13.045 d; the periodogram's noise floor is SNR 2.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.608045 d | 338.1 | 0.806 | 4.358 | 8 | unstable |
| 2.708424 d | 364.7 | 0.618 | 4.22 | 8 | unstable |
| 0.5836365 d | 163.9 | 0.652 | 4.22 | 37 | candidate |
| 1.04295 d | 216.1 | 0.659 | 4.188 | 21 | candidate |
| 1.281245 d | 296.7 | 0.396 | 4.011 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

