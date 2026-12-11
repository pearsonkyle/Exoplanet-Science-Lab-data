# HD 219134

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 283722336 | 5 | 2 min | 78,911 | 2458765 to 2460610 |

## HD 219134 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | 37 | 1.41 | 0.01825 +0.00039 −0.00043 | 85.20 +0.05 −0.05 | 0.913 +0.003 −0.003 | 10.92 +0.10 −0.10 | 0.978 +0.011 −0.011 | 333 +14 −15 | ok, 37 windows |

**All missions on one line:** 37 times over 5.0 yr; T0 2459907.248401 ± 0.000163, P 3.09293775 ± 7.1e-7 d; χ²ᵣ 1.066, scatter 1.494 min (median error 1.41 min). No flag.

No period stands out in the O − C.

Period change (not significant): 158.3 ± 100 ms/yr (ΔBIC 0.9371).

![O − C of HD 219134 b](figures/HD_219134_b_oc.svg)

![HD 219134 b folded, TESS](figures/HD_219134_b_tess_fold.svg)

## HD 219134 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 16 | 1.63 | 0.01700 +0.00024 −0.00023 | 87.27 +0.04 −0.04 | 0.825 +0.005 −0.006 | 18.38 +0.18 −0.17 | 1.580 +0.016 −0.014 | 289 +8 −8 | ok, 16 windows |

**All missions on one line:** 16 times over 5.0 yr; T0 2459963.583269 ± 0.000251, P 6.76504693 ± 2.4e-6 d; χ²ᵣ 0.9413, scatter 1.317 min (median error 1.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6.158 ± 320 ms/yr (ΔBIC 2.772).

![O − C of HD 219134 c](figures/HD_219134_c_oc.svg)

![HD 219134 c folded, TESS](figures/HD_219134_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 219134 b, HD 219134 c subtracted; 78,485 points over 1845.61 d, white noise 109.2 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 6.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.077 d | 112.4 | 3.43 | 8.901 | 2 | untested (single event: one transit carries 64% of the SNR²) |
| 50.61545 d | 112.4 | 3.43 | 8.901 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 70.08292 d | 112.4 | 3.43 | 8.901 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 60.69141 d | 106.7 | 3.46 | 8.73 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 57.49712 d | 106.7 | 3.46 | 8.73 | 2 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

