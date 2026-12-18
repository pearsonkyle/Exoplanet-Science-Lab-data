# TOI-1736

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 408618999 | 8 | 2 min | 129,607 | 2458791 to 2460663 |

## TOI-1736 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 24 | 6.5 | 0.02055 +0.00026 −0.00030 | 87.03 +0.31 −0.29 | 0.578 +0.035 −0.042 | 11.15 +0.39 −0.35 | 4.079 +0.029 −0.026 | 422 +11 −12 | ok, 24 windows |

**All missions on one line:** 24 times over 5.1 yr; T0 2459648.638421 ± 0.001030, P 7.07308985 ± 1.1e-5 d; χ²ᵣ 1.518, scatter 10.51 min (median error 6.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1564 ± 1270 ms/yr (ΔBIC 0.8851).

![O − C of TOI-1736 b](figures/TOI-1736_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 140.4 m/s, mass < 1.346 M Jup (95%), e held. The catalogue: K 4.01 m/s, 0.03870013 M Jup, e 0.

![TOI-1736 b folded, TESS](figures/TOI-1736_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1736 b subtracted; 129,040 points over 1872.13 d, white noise 463.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.10114 d | 670.9 | 1.78 | 9.136 | 2 | alias (single event: one transit carries 89% of the SNR²) |
| 63.80784 d | 670.4 | 1.78 | 9.132 | 2 | alias (single event: one transit carries 89% of the SNR²) |
| 88.11558 d | 670.3 | 1.78 | 9.131 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 83.35046 d | 415.5 | 2.1 | 8.461 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 2.6σ; another planet's transit or a gap's edge?)) |
| 56.95891 d | 423.5 | 1.93 | 8.328 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 2.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

