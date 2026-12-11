# HD 73583

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 101011575 | 4 | 2 min | 63,041 | 2458518 to 2460717 |

## HD 73583 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 11 | 1.56 | 0.03995 +0.00050 −0.00057 | 88.34 +0.13 −0.12 | 0.638 +0.029 −0.032 | 20.29 +0.62 −0.62 | 2.161 +0.021 −0.020 | 1596 +40 −45 | ok, not converged, 11 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 11 times over 6.0 yr; T0 2459835.688653 ± 0.000394, P 6.39805010 ± 2.7e-6 d; χ²ᵣ 1.214, scatter 2.188 min (median error 1.56 min). No flag.

No period stands out in the O − C.

Period change (not significant): -444.3 ± 345 ms/yr (ΔBIC 0.3811).

![O − C of HD 73583 b](figures/HD_73583_b_oc.svg)

![HD 73583 b folded, TESS](figures/HD_73583_b_tess_fold.svg)

## HD 73583 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 4.74 | 0.03318 +0.00067 −0.00079 | 89.69 +0.18 −0.16 | 0.241 +0.112 −0.138 | 41.62 +1.11 −1.26 | 3.645 +0.065 −0.045 | 1101 +45 −52 | ok, 5 windows |

**All missions on one line:** 5 times over 4.0 yr; T0 2460270.529388 ± 0.000868, P 18.87926045 ± 2.7e-5 d; χ²ᵣ 0.1868, scatter 1.727 min (median error 4.74 min). No flag.

![O − C of HD 73583 c](figures/HD_73583_c_oc.svg)

![HD 73583 c folded, TESS](figures/HD_73583_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 73583 b, HD 73583 c subtracted; 62,780 points over 2199.08 d, white noise 672.7 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.50491 d | 792.3 | 4.09 | 12.42 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 44.3831 d | 792.2 | 4.09 | 12.42 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 47.24653 d | 791.3 | 4.09 | 12.4 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 52.53413 d | 801 | 5.25 | 12.38 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 45.96736 d | 801 | 5.25 | 12.38 | 2 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

