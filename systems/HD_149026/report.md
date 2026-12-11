# HD 149026

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 255930614 | 6 | 2 min | 82,325 | 2458956 to 2460480 |

## HD 149026 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 40 | 0.543 | 0.05125 +0.00022 −0.00020 | 85.91 +0.41 −0.35 | 0.460 +0.031 −0.037 | 6.47 +0.13 −0.11 | 3.230 +0.008 −0.007 | 2626 +23 −21 | ok, 40 windows |

**All missions on one line:** 40 times over 4.2 yr; T0 2459742.671584 ± 0.000063, P 2.87588831 ± 2.9e-7 d; χ²ᵣ 1.069, scatter 0.5734 min (median error 0.543 min). No flag.

No period stands out in the O − C.

Period change (not significant): -42.65 ± 45.9 ms/yr (ΔBIC 2.768).

![O − C of HD 149026 b](figures/HD_149026_b_oc.svg)

![HD 149026 b folded, TESS](figures/HD_149026_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 149026 b subtracted; 81,893 points over 1523.84 d, white noise 324.7 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 5.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.42629 d | 279.7 | 4.28 | 7.752 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 75.98366 d | 279.7 | 4.28 | 7.752 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 69.07606 d | 279.7 | 4.28 | 7.752 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 63.31972 d | 279.7 | 4.28 | 7.752 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 13.02104 d | 115.3 | 4.21 | 7.054 | 8 | alias (inconsistent depths: χ²/dof 6.6) |

![Periodogram, TESS](figures/residual_tess.svg)

