# HD 1397

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394137592 | 6 | 2 min, 30 min | 81,431 | 2458325 to 2461205 |

## HD 1397 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 12 | 1.18 | 0.04480 +0.00023 −0.00016 | 88.75 +0.58 −0.53 | 0.205 +0.081 −0.094 | 10.18 +0.15 −0.21 | 8.537 +0.023 −0.020 | 2007 +21 −15 | ok, not converged, 12 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 12 times over 7.8 yr; T0 2459901.008809 ± 0.000228, P 11.53621490 ± 2.0e-6 d; χ²ᵣ 0.9376, scatter 1.117 min (median error 1.18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -138 ± 647 ms/yr (ΔBIC 2.439).

![O − C of HD 1397 b](figures/HD_1397_b_oc.svg)

![HD 1397 b folded, TESS](figures/HD_1397_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 1397 b subtracted; 80,912 points over 2879.19 d, white noise 288.4 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.65178 d | 211.3 | 15.8 | 9.263 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 78.09597 d | 252.1 | 12.2 | 9.017 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 61.11859 d | 252.1 | 12.2 | 9.017 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 59.81819 d | 251.9 | 12.2 | 9.014 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 75.98527 d | 251.8 | 12.2 | 9.013 | 2 | alias (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

