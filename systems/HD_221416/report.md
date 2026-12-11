# HD 221416

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441462736 | 4 | 2 min | 62,151 | 2458354 to 2461291 |

## HD 221416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 6 | 4.02 | 0.02986 +0.00033 −0.00032 | 85.56 +0.20 −0.21 | 0.777 +0.015 −0.015 | 9.04 +0.24 −0.25 | 9.144 +0.072 −0.075 | 892 +20 −19 | ok, 6 windows |

**All missions on one line:** 6 times over 8.0 yr; T0 2460342.090794 ± 0.001060, P 14.28115816 ± 1.2e-5 d; χ²ᵣ 1.069, scatter 3.358 min (median error 4.02 min). No flag.

![O − C of HD 221416 b](figures/HD_221416_b_oc.svg)

![HD 221416 b folded, TESS](figures/HD_221416_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 221416 b subtracted; 61,647 points over 2936.62 d, white noise 324 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 5.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.284331 d | 121.7 | 1.46 | 5.738 | 23 | candidate |
| 2.57112 d | 85.62 | 1.75 | 5.386 | 34 | candidate |
| 10.71362 d | 125.5 | 4 | 5.335 | 9 | residue |
| 3.777293 d | 69.01 | 5.5 | 5.281 | 24 | candidate |
| 2.400505 d | 76.83 | 2.02 | 5.278 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

