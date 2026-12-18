# TOI-1268

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 142394656 | 8 | 2 min | 123,594 | 2458711 to 2460395 |

## TOI-1268 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 24 | 0.815 | 0.08962 +0.00045 −0.00037 | 89.58 +0.29 −0.26 | 0.145 +0.087 −0.097 | 18.48 +0.15 −0.31 | 3.892 +0.013 −0.011 | 8031 +81 −66 | ok, not converged, 24 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 24 times over 4.6 yr; T0 2459454.100809 ± 0.000141, P 8.15773162 ± 1.9e-6 d; χ²ᵣ 1.435, scatter 1.094 min (median error 0.815 min). No flag.

No period stands out in the O − C.

Period change (not significant): -342.7 ± 263 ms/yr (ΔBIC 0.7327).

![O − C of TOI-1268 b](figures/TOI-1268_b_oc.svg)

**Velocities:** no velocities.

![TOI-1268 b folded, TESS](figures/TOI-1268_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1268 b subtracted; 123,098 points over 1683.38 d, white noise 1078 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.08985 d | 1652 | 6.33 | 12.91 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 87.71188 d | 1375 | 6.41 | 12.53 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 77.96612 d | 1375 | 6.41 | 12.53 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 64.8913 d | 1908 | 4.52 | 12.2 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 75.70764 d | 1626 | 3.53 | 11.79 | 3 | alias (one transit deviates (epoch 2, -3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

