# HD 152843

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349488688 | 3 | 2 min | 40,580 | 2458984 to 2460480 |

## HD 152843 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 8.45 | 0.01974 +0.00057 −0.00055 | 89.18 +0.50 −0.43 | 0.227 +0.116 −0.137 | 15.87 +0.25 −0.30 | 5.565 +0.098 −0.155 | 390 +23 −21 | ok, 5 windows |

**All missions on one line:** 5 times over 4.0 yr; T0 2459296.422902 ± 0.002220, P 11.62064728 ± 5.8e-5 d; χ²ᵣ 0.5469, scatter 4.081 min (median error 8.45 min). No flag.

![O − C of HD 152843 b](figures/HD_152843_b_oc.svg)

![HD 152843 b folded, TESS](figures/HD_152843_b_tess_fold.svg)

## HD 152843 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 2.32 | 0.03772 +0.00052 −0.00052 | 88.95 +0.13 −0.12 | 0.412 +0.040 −0.045 | 22.44 +0.41 −0.43 | 6.329 +0.044 −0.046 | 1423 +39 −39 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![HD 152843 c folded, TESS](figures/HD_152843_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 152843 b, HD 152843 c subtracted; 40,344 points over 1495.99 d, white noise 525.3 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 4.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.71729 d | 221.4 | 1.56 | 5.71 | 7 | alias |
| 5.552767 d | 177.4 | 1.47 | 5.137 | 9 | alias |
| 3.242499 d | 151.1 | 0.913 | 5.076 | 19 | candidate |
| 6.56821 d | 153.1 | 2.52 | 4.997 | 7 | alias |
| 3.947734 d | 165 | 0.904 | 4.913 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

