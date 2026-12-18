# TIC 142589416

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 142589416 | 10 | 30 min, 10 min, 3 min | 41,692 | 2458683 to 2460367 |

## TIC 142589416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 110 | folded (SNR 11.7) | — | 0.03402 +0.00185 −0.00193 | 85.61 +0.63 −0.53 | 0.703 +0.054 −0.077 | 9.18 +0.46 −0.49 | 1.333 +0.085 −0.082 | 1158 +129 −128 | ok, 109 windows |

TESS: too shallow to time transit by transit; all 136 transits folded at one period: T0 2459526.12424 ± 0.00115, P 2.0951990 ± 0.00000495 d, 1060 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 3014 m/s, mass < 14.59 M Jup (95%), e held.

![TIC 142589416 b folded, TESS](figures/TIC_142589416_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 142589416 b subtracted; 41,450 points over 1684.06 d, white noise 2332 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.28. Listed: 79.07015 d (4136 ppm, SNR 8.281, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.804941 d | 1210 | 1.5 | 9.324 | 46 | candidate |
| 79.07015 d | 4136 | 2.66 | 8.281 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 83.04679 d | 3152 | 3.41 | 8.24 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 67.94853 d | 2727 | 2.89 | 7.627 | 3 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 24, 2.9σ; another planet's transit or a gap's edge?)) |
| 87.80123 d | 3014 | 3.4 | 7.618 | 2 | candidate (single event: one transit carries 85% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

