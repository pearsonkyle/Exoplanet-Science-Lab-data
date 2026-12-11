# HD 332231

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 199376584 | 7 | 2 min | 115,543 | 2458683 to 2460559 |

## HD 332231 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 0.637 | 0.07024 +0.00020 −0.00017 | 89.81 +0.13 −0.17 | 0.085 +0.073 −0.058 | 24.90 +0.09 −0.21 | 6.127 +0.011 −0.011 | 4934 +28 −24 | ok, 8 windows |

**All missions on one line:** 8 times over 5.0 yr; T0 2459927.247739 ± 0.003140, P 18.71203126 ± 9.5e-5 d; χ²ᵣ 427.9, scatter 10.66 min (median error 0.637 min). Flags: excess scatter.

Period change (not significant): 13510 ± 11300 ms/yr (ΔBIC -613.3).

![O − C of HD 332231 b](figures/HD_332231_b_oc.svg)

![HD 332231 b folded, TESS](figures/HD_332231_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 332231 b subtracted; 114,947 points over 1875.85 d, white noise 409.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.59699 d | 216.5 | 3.72 | 6.983 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 97.22973 d | 157.2 | 5.76 | 6.75 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 84.8391 d | 270.9 | 3.46 | 6.708 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 77.76917 d | 270.9 | 3.46 | 6.708 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 71.78693 d | 270.9 | 3.46 | 6.708 | 2 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

