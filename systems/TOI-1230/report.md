# TOI-1230

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 287156968 | 11 | 2 min | 183,752 | 2458599 to 2460881 |

## TOI-1230.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 16.3 | 0.02216 +0.00048 −0.00054 | 89.76 +0.17 −0.25 | 0.123 +0.122 −0.085 | 29.05 +0.64 −0.81 | 6.649 +0.138 −0.113 | 491 +21 −23 | ok, 10 windows |

**All missions on one line:** 10 times over 6.2 yr; T0 2459848.119206 ± 0.004160, P 25.05724515 ± 1.1e-4 d; χ²ᵣ 1.778, scatter 18.4 min (median error 16.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7177 ± 12700 ms/yr (ΔBIC 1.735).

![O − C of TOI-1230.01](figures/TOI-1230.01_oc.svg)

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 404.7 m/s, mass < 5.527 M Jup (95%), e held.

![TOI-1230.01 folded, TESS](figures/TOI-1230.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1230.01 subtracted; 183,028 points over 2282.07 d, white noise 830.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.86605 d | 552.4 | 2.43 | 8.457 | 4 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 36, 4.0σ; another planet's transit or a gap's edge?)) |
| 87.45766 d | 603.5 | 2.64 | 7.812 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 94.55742 d | 714.7 | 2.43 | 7.636 | 2 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 24, 3.3σ; another planet's transit or a gap's edge?)) |
| 75.64593 d | 714.7 | 2.43 | 7.636 | 2 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 30, 3.3σ; another planet's transit or a gap's edge?)) |
| 84.05104 d | 712.5 | 2.43 | 7.597 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 27, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

