# TOI-1248

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232612416 | 39 | 2 min | 613,314 | 2458683 to 2460663 |

## TOI-1248 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 195 | 195 | 1.68 | 0.07178 +0.00049 −0.00057 | 87.35 +0.18 −0.19 | 0.596 +0.026 −0.030 | 12.89 +0.29 −0.31 | 2.308 +0.014 −0.013 | 5152 +71 −81 | ok, 98 windows |

TESS fit: 98 of 195 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 195 times over 5.4 yr; T0 2459659.435969 ± 0.000083, P 4.36015663 ± 5.4e-7 d; χ²ᵣ 0.9146, scatter 1.627 min (median error 1.68 min). No flag.

No period stands out in the O − C.

Period change (not significant): 37.73 ± 68.1 ms/yr (ΔBIC 4.966).

![O − C of TOI-1248 b](figures/TOI-1248_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 612.5 m/s, mass < 4.585 M Jup (95%), e held. The catalogue: K 11.5 m/s, 0.08621004 M Jup, e 0.

![TOI-1248 b folded, TESS](figures/TOI-1248_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1248 b subtracted; 610,736 points over 1979.43 d, white noise 1840 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.85606 d | 395.2 | 1.67 | 6.365 | 23 | candidate (one transit deviates (epoch 62, 5.0σ; another planet's transit or a gap's edge?)) |
| 69.52196 d | 458 | 2.24 | 5.998 | 11 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 25, 4.2σ; another planet's transit or a gap's edge?)) |
| 72.97689 d | 347.2 | 2.7 | 5.332 | 14 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 24, 4.5σ; another planet's transit or a gap's edge?)) |
| 29.39854 d | 246.5 | 2.35 | 5.236 | 28 | alias |
| 48.94758 d | 283.5 | 2.75 | 5.074 | 17 | alias (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 36, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

