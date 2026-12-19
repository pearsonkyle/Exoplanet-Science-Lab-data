# TOI-2025

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 394050135 | 20 | 30 min, 2 min | 200,581 | 2458683 to 2460663 |

## TOI-2025 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | 47 | 1.62 | 0.07423 +0.00060 −0.00066 | 87.18 +0.85 −0.60 | 0.371 +0.066 −0.103 | 12.46 +0.43 −0.36 | 3.628 +0.019 −0.020 | 5511 +90 −97 | ok, not converged, 47 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 47 times over 5.4 yr; T0 2459825.916255 ± 0.000182, P 8.87208330 ± 2.9e-6 d; χ²ᵣ 1.081, scatter 3.091 min (median error 1.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): 94.35 ± 307 ms/yr (ΔBIC 3.748).

![O − C of TOI-2025 b](figures/TOI-2025_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1105 m/s, mass < 12 M Jup (95%), e held. The catalogue: K 341 m/s, 3.6 M Jup, e 0.394.

![TOI-2025 b folded, TESS](figures/TOI-2025_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2025 b subtracted; 199,546 points over 1979.4 d, white noise 1604 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.42791 d | 330.9 | 4.33 | 6.458 | 13 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 23, 5.9σ; another planet's transit or a gap's edge?)) |
| 14.13812 d | 136.7 | 8.04 | 6.099 | 33 | candidate (inconsistent depths: χ²/dof 4.3) |
| 41.33064 d | 305.4 | 4.31 | 5.749 | 12 | candidate |
| 100.0197 d | 313.2 | 6.19 | 5.373 | 7 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 10, 6.9σ; another planet's transit or a gap's edge?)) |
| 25.33652 d | 212.8 | 4.83 | 5.262 | 17 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 40, 6.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

