# HD 22946

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 100990000 | 6 | 2 min | 105,250 | 2458386 to 2461260 |

## HD 22946 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 4.99 | 0.02207 +0.00035 −0.00035 | 89.48 +0.04 −0.04 | 0.464 +0.028 −0.030 | 50.96 +0.72 −0.74 | 6.476 +0.057 −0.059 | 487 +16 −15 | ok, 4 windows |

**All missions on one line:** 4 times over 7.0 yr; T0 2459326.237641 ± 0.001570, P 47.42501819 ± 9.2e-5 d; χ²ᵣ 2.156, scatter 3.725 min (median error 4.99 min). No flag.

![O − C of HD 22946 d](figures/HD_22946_d_oc.svg)

![HD 22946 d folded, TESS](figures/HD_22946_d_tess_fold.svg)

## TOI-411 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 15.5) | — | 0.01117 +0.00036 −0.00035 | 89.14 +0.60 −0.88 | 0.147 +0.150 −0.102 | 9.83 +0.13 −0.13 | 3.137 +0.054 −0.109 | 125 +8 −8 | ok, 39 windows |

TESS: too shallow to time transit by transit; all 48 transits folded at one period: T0 2459824.07497 ± 0.00267, P 4.0402867 ± 0.000013 d, 121 ppm in the fold.

**Timing:** no transit could be timed one by one.

![TOI-411 b folded, TESS](figures/TOI-411_b_tess_fold.svg)

## TOI-411 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 5.02 | 0.01851 +0.00034 −0.00033 | 88.56 +0.16 −0.13 | 0.417 +0.036 −0.043 | 17.54 +0.24 −0.26 | 3.726 +0.056 −0.051 | 343 +13 −12 | ok, not converged, 14 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 14 times over 7.9 yr; T0 2459573.252212 ± 0.000944, P 9.57309380 ± 8.3e-6 d; χ²ᵣ 1.124, scatter 6.1 min (median error 5.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): -279.8 ± 826 ms/yr (ΔBIC 2.51).

![O − C of TOI-411 c](figures/TOI-411_c_oc.svg)

![TOI-411 c folded, TESS](figures/TOI-411_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 22946 d, TOI-411 b, TOI-411 c subtracted; 104,676 points over 2874.37 d, white noise 339.2 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.78593 d | 96.1 | 6.69 | 6.002 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 64.57237 d | 103.7 | 6.69 | 5.932 | 3 | alias (single event: one transit carries 55% of the SNR²) |
| 86.09649 d | 103.7 | 6.69 | 5.932 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 33.79254 d | 149.2 | 1.75 | 5.888 | 6 | candidate |
| 81.17571 d | 105.9 | 6.69 | 5.838 | 2 | alias (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

