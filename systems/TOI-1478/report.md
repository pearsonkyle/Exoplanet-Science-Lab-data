# TOI-1478

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 409794137 | 6 | 30 min, 2 min | 64,893 | 2458492 to 2461072 |

## TOI-1478 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | 13 | 0.703 | 0.09659 +0.00071 −0.00072 | 88.97 +0.23 −0.19 | 0.332 +0.052 −0.070 | 19.47 +0.40 −0.40 | 3.956 +0.017 −0.018 | 9331 +137 −139 | ok, 13 windows |

**All missions on one line:** 13 times over 7.1 yr; T0 2460012.778455 ± 0.000222, P 10.18021288 ± 2.4e-6 d; χ²ᵣ 2.325, scatter 1.551 min (median error 0.703 min). No flag.

No period stands out in the O − C.

Period change (not significant): -173.1 ± 237 ms/yr (ΔBIC 1.324).

![O − C of TOI-1478 b](figures/TOI-1478_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 526 m/s, mass < 5.447 M Jup (95%), e held. The catalogue: K 81.5 m/s, 0.88 M Jup, e 0.055.

![TOI-1478 b folded, TESS](figures/TOI-1478_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1478 b subtracted; 64,586 points over 2579.99 d, white noise 1114 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.75949 d | 685.1 | 3.28 | 8.25 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 70.41963 d | 760.9 | 3.28 | 7.973 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 59.15249 d | 760.9 | 3.28 | 7.973 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 50.99352 d | 760.9 | 3.28 | 7.973 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 47.33767 d | 562.5 | 3.28 | 7.179 | 3 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

