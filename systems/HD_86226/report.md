# HD 86226

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 22221375 | 6 | 2 min | 97,334 | 2458544 to 2461100 |

## HD 86226 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 35 | 3.44 | 0.01949 +0.00011 −0.00027 | 86.36 +0.26 −0.33 | 0.642 +0.033 −0.025 | 9.94 +0.37 −0.34 | 2.459 +0.020 −0.013 | 380 +4 −11 | ok, not converged, 35 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 35 times over 7.0 yr; T0 2460141.100685 ± 0.000495, P 3.98465776 ± 2.0e-6 d; χ²ᵣ 1.874, scatter 5.295 min (median error 3.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): 125.7 ± 199 ms/yr (ΔBIC 2.811).

![O − C of HD 86226 c](figures/HD_86226_c_oc.svg)

![HD 86226 c folded, TESS](figures/HD_86226_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 86226 c subtracted; 96,881 points over 2555.32 d, white noise 285.3 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.32052 d | 383.7 | 2.35 | 11.12 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 76.37714 d | 383.7 | 2.35 | 11.1 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 86.92619 d | 306.6 | 4.61 | 10.69 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 67.60872 d | 298.6 | 4.61 | 10.69 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 70.20906 d | 297.5 | 4.61 | 10.68 | 2 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

