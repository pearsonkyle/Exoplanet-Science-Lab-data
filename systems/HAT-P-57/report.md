# HAT-P-57

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 317520667 | 1 | 2 min | 11,537 | 2460480 to 2460506 |

## HAT-P-57 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 1.27 | 0.10546 +0.00113 −0.00125 | 86.94 +2.02 −1.76 | 0.298 +0.144 −0.191 | 5.57 +0.21 −0.32 | 3.624 +0.053 −0.039 | 11122 +241 −262 | ok, 6 windows |

**All missions on one line:** 6 times over 0.1 yr; T0 2460492.754947 ± 0.000428, P 2.46543026 ± 1.3e-4 d; χ²ᵣ 1.514, scatter 1.273 min (median error 1.27 min). No flag.

![O − C of HAT-P-57 b](figures/HAT-P-57_b_oc.svg)

![HAT-P-57 b folded, TESS](figures/HAT-P-57_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-57 b subtracted; 11,446 points over 26.4054 d, white noise 1128 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.900129 d | 2121 | 1.86 | 5.41 | 3 | candidate |
| 1.111469 d | 981 | 1.42 | 4.928 | 15 | candidate |
| 1.655583 d | 1108 | 1.67 | 4.784 | 10 | alias |
| 0.7362521 d | 694.4 | 1.89 | 4.761 | 23 | candidate |
| 1.473806 d | 1062 | 1.62 | 4.671 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

