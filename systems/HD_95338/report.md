# HD 95338

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 304142124 | 7 | 2 min, 10 min | 107,570 | 2458570 to 2461074 |

## HD 95338 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.08 | 0.04426 +0.00032 −0.00033 | 89.65 +0.05 −0.05 | 0.368 +0.040 −0.044 | 66.83 +1.10 −1.28 | 5.596 +0.027 −0.024 | 1959 +28 −29 | ok, 4 windows |

**All missions on one line:** 4 times over 6.8 yr; T0 2459907.264552 ± 0.000469, P 55.08268772 ± 2.9e-5 d; χ²ᵣ 1.955, scatter 0.9235 min (median error 1.08 min). No flag.

![O − C of HD 95338 b](figures/HD_95338_b_oc.svg)

![HD 95338 b folded, TESS](figures/HD_95338_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 95338 b subtracted; 107,132 points over 2503.41 d, white noise 356.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.56. Listed: 0.5291611 d (35.94 ppm, SNR 10.36, 318 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5291611 d | 35.94 | 1.83 | 10.36 | 318 | threshold |
| 3.442081 d | 47.77 | 4.19 | 8.245 | 48 | candidate |
| 1.058336 d | 50.86 | 1.14 | 8.227 | 157 | alias |
| 6.884172 d | 70.07 | 3.4 | 7.366 | 23 | alias |
| 95.59145 d | 144.2 | 7.28 | 7.096 | 2 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

