# HD 219666

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266980320 | 8 | 2 min | 123,089 | 2458325 to 2461233 |

## HD 219666 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | 30 | 2.27 | 0.04256 +0.00051 −0.00051 | 86.32 +0.15 −0.17 | 0.838 +0.012 −0.012 | 13.07 +0.38 −0.40 | 2.193 +0.025 −0.023 | 1811 +44 −43 | ok, not converged, 30 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 30 times over 7.9 yr; T0 2460296.439281 ± 0.000277, P 6.03447001 ± 1.6e-6 d; χ²ᵣ 0.905, scatter 2.037 min (median error 2.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): 183.5 ± 142 ms/yr (ΔBIC 1.729).

![O − C of HD 219666 b](figures/HD_219666_b_oc.svg)

![HD 219666 b folded, TESS](figures/HD_219666_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 219666 b subtracted; 122,448 points over 2907.49 d, white noise 680.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.39229 d | 300.7 | 2.51 | 6.683 | 4 | candidate |
| 4.000645 d | 184.8 | 0.69 | 6.666 | 42 | alias |
| 90.05181 d | 265.2 | 3.24 | 6.073 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 17.98774 d | 150.1 | 3.94 | 5.687 | 9 | candidate |
| 5.250978 d | 69.73 | 3.62 | 5.238 | 33 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

