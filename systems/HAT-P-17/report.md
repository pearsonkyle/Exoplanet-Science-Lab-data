# HAT-P-17

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266593143 | 5 | 2 min | 80,439 | 2458711 to 2460584 |

## HAT-P-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 0.389 | 0.12099 +0.00058 −0.00066 | 89.27 +0.12 −0.11 | 0.290 +0.039 −0.046 | 22.59 +0.27 −0.27 | 4.056 +0.012 −0.012 | 14638 +141 −159 | ok, 11 windows |

**All missions on one line:** 11 times over 5.1 yr; T0 2459918.745112 ± 0.000110, P 10.33853470 ± 1.7e-6 d; χ²ᵣ 1.821, scatter 0.4581 min (median error 0.389 min). No flag.

No period stands out in the O − C.

Period change (not significant): 397.5 ± 184 ms/yr (ΔBIC -6.135).

![O − C of HAT-P-17 b](figures/HAT-P-17_b_oc.svg)

![HAT-P-17 b folded, TESS](figures/HAT-P-17_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-17 b subtracted; 80,028 points over 1872.97 d, white noise 930.4 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.81244 d | 928.3 | 1.42 | 7.675 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 58.30064 d | 742.8 | 2.16 | 7.493 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 75.79084 d | 742.5 | 2.16 | 7.491 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 68.90076 d | 742.3 | 2.16 | 7.489 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 8.978397 d | 373.6 | 0.824 | 6.168 | 13 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

