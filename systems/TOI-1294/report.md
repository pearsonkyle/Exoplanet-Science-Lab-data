# TOI-1294

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219015370 | 15 | 30 min, 2 min | 142,763 | 2458683 to 2460506 |

## TOI-1294 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | 84 | 3.73 | 0.05909 +0.00050 −0.00047 | 83.19 +0.31 −0.28 | 0.813 +0.012 −0.015 | 6.85 +0.20 −0.17 | 2.987 +0.028 −0.026 | 3491 +59 −55 | ok, 84 windows |

**All missions on one line:** 84 times over 5.0 yr; T0 2459616.178589 ± 0.000282, P 3.91527222 ± 1.9e-6 d; χ²ᵣ 0.8577, scatter 4.382 min (median error 3.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): 109.3 ± 221 ms/yr (ΔBIC 4.187).

![O − C of TOI-1294 b](figures/TOI-1294_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 363.4 m/s, mass < 3.049 M Jup (95%), e held. The catalogue: K 23.4 m/s, 0.20105188 M Jup, e 0.

![TOI-1294 b folded, TESS](figures/TOI-1294_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1294 b subtracted; 142,063 points over 1822.91 d, white noise 1596 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.38494 d | 330.1 | 3.12 | 5.943 | 13 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 92, 4.5σ; another planet's transit or a gap's edge?)) |
| 31.7975 d | 259.7 | 5.97 | 5.75 | 10 | alias (one transit deviates (epoch 56, 4.0σ; another planet's transit or a gap's edge?)) |
| 91.22812 d | 343.6 | 6.58 | 5.734 | 5 | alias |
| 29.27494 d | 452.1 | 1.76 | 5.61 | 11 | candidate |
| 33.39279 d | 204.9 | 8.66 | 5.472 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

