# HD 207496

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290348383 | 7 | 2 min | 112,861 | 2458654 to 2461177 |

## HD 207496 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 20 | 1.83 | 0.02833 +0.00036 −0.00036 | 87.34 +0.22 −0.23 | 0.648 +0.033 −0.032 | 17.61 +0.59 −0.63 | 1.821 +0.018 −0.017 | 802 +21 −20 | ok, not converged, 20 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 20 times over 6.9 yr; T0 2459599.176819 ± 0.000298, P 6.44100591 ± 1.9e-6 d; χ²ᵣ 1.327, scatter 2.445 min (median error 1.83 min). No flag.

No period stands out in the O − C.

Period change (not significant): 35.96 ± 256 ms/yr (ΔBIC 2.97).

![O − C of HD 207496 b](figures/HD_207496_b_oc.svg)

![HD 207496 b folded, TESS](figures/HD_207496_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 207496 b subtracted; 112,344 points over 2523.47 d, white noise 374.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.95167 d | 2492 | 3.21 | 44.07 | 1 | alias (1 transit with data) |
| 73.81762 d | 2491 | 3.21 | 44.05 | 1 | alias (1 transit with data) |
| 86.12236 d | 2490 | 3.21 | 44.05 | 1 | alias (1 transit with data) |
| 81.35876 d | 1938 | 3.2 | 39.74 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, -16.7σ; another planet's transit or a gap's edge?)) |
| 97.63051 d | 1938 | 3.2 | 39.74 | 2 | untested (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 15, -16.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

