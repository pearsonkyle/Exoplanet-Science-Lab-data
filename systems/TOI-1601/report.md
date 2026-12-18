# TOI-1601

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139375960 | 2 | 30 min, 2 min | 13,877 | 2458791 to 2460636 |

## TOI-1601 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 2.76 | 0.05972 +0.00064 −0.00062 | 88.30 +1.11 −1.04 | 0.201 +0.114 −0.130 | 6.75 +0.12 −0.19 | 6.298 +0.053 −0.052 | 3566 +76 −73 | ok, 7 windows |

**All missions on one line:** 7 times over 5.0 yr; T0 2459971.592852 ± 0.000599, P 5.33174449 ± 3.7e-6 d; χ²ᵣ 0.6555, scatter 1.73 min (median error 2.76 min). No flag.

![O − C of TOI-1601 b](figures/TOI-1601_b_oc.svg)

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 509.1 m/s, mass < 5.847 M Jup (95%), e held. The catalogue: K 107.8 m/s, 1.21763817 M Jup, e 0.

![TOI-1601 b folded, TESS](figures/TOI-1601_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1601 b subtracted; 13,770 points over 1845.3 d, white noise 1062 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 3.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.19647 d | 447.2 | 4.24 | 6.615 | 5 | candidate |
| 8.245994 d | 331.6 | 4.15 | 5.591 | 6 | candidate |
| 4.159937 d | 255.5 | 4.4 | 5.281 | 10 | alias (one transit deviates (epoch 1, 3.4σ; another planet's transit or a gap's edge?)) |
| 9.203716 d | 442.7 | 3.92 | 5.251 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 8.016062 d | 566.8 | 1.9 | 5.178 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

