# HD 35843

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 7422496 | 7 | 2 min | 127,270 | 2458438 to 2461046 |

## HD 35843 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 2.89 | 0.02678 +0.00054 −0.00059 | 89.56 +0.06 −0.06 | 0.485 +0.048 −0.060 | 60.06 +1.92 −1.74 | 5.793 +0.082 −0.069 | 717 +29 −31 | ok, 3 windows |

**All missions on one line:** 3 times over 2.1 yr; T0 2458986.944638 ± 0.001070, P 46.96214869 ± 1.5e-4 d; χ²ᵣ 0.1473, scatter 0.7754 min (median error 2.89 min). No flag.

![O − C of HD 35843 c](figures/HD_35843_c_oc.svg)

![HD 35843 c folded, TESS](figures/HD_35843_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 35843 c subtracted; 126,706 points over 2607.85 d, white noise 534.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.92168 d | 362.3 | 2.19 | 6.004 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 9.414952 d | 169.8 | 0.935 | 5.761 | 20 | alias |
| 30.2104 d | 313.2 | 1.19 | 5.734 | 4 | candidate |
| 34.46499 d | 209.7 | 1.6 | 5.511 | 6 | candidate |
| 21.88294 d | 137 | 3.1 | 5.48 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

