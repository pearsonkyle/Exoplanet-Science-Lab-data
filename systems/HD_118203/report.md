# HD 118203

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 286923464 | 5 | 2 min | 73,492 | 2458711 to 2460395 |

## HD 118203 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 0.684 | 0.05507 +0.00013 −0.00008 | 89.40 +0.40 −0.68 | 0.061 +0.070 −0.041 | 7.39 +0.02 −0.04 | 5.637 +0.008 −0.008 | 3033 +14 −9 | ok, not converged, 18 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 18 times over 4.6 yr; T0 2459442.725424 ± 0.000147, P 6.13498736 ± 1.3e-6 d; χ²ᵣ 1.74, scatter 1.262 min (median error 0.684 min). No flag.

No period stands out in the O − C.

Period change (not significant): 24.53 ± 226 ms/yr (ΔBIC 2.87).

![O − C of HD 118203 b](figures/HD_118203_b_oc.svg)

![HD 118203 b folded, TESS](figures/HD_118203_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 118203 b subtracted; 73,178 points over 1683.38 d, white noise 318.3 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.22528 d | 472.9 | 4.93 | 8.24 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 53.44382 d | 472.5 | 4.93 | 8.233 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 57.1296 d | 472.4 | 4.93 | 8.233 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 61.36142 d | 472.4 | 4.93 | 8.232 | 2 | untested (single event: one transit carries 54% of the SNR²) |
| 14.33529 d | 239.1 | 3.44 | 6.725 | 6 | candidate (inconsistent depths: χ²/dof 9.8) |

![Periodogram, TESS](figures/residual_tess.svg)

