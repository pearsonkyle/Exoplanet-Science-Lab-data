# TOI-1680

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 259168516 | 43 | 2 min, 3 min | 664,085 | 2458683 to 2460663 |

## TOI-1680 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 195 | folded (SNR 36.6) | — | 0.06200 +0.00105 −0.00117 | 89.70 +0.20 −0.20 | 0.171 +0.105 −0.112 | 32.13 +0.52 −0.68 | 1.194 +0.015 −0.013 | 3844 +131 −143 | ok, 194 windows |

TESS: too shallow to time transit by transit; all 245 transits folded at one period: T0 2459671.80347 ± 0.00103, P 4.8026364 ± 0.00000865 d, 4080 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 14200 m/s, mass < 42.85 M Jup (95%), e held.

![TOI-1680 b folded, TESS](figures/TOI-1680_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1680 b subtracted; 661,225 points over 1979.43 d, white noise 8220 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.02076 d | 1199 | 1.35 | 6.108 | 55 | candidate (one transit deviates (epoch 140, 3.5σ; another planet's transit or a gap's edge?)) |
| 24.41632 d | 1701 | 0.918 | 5.846 | 36 | candidate |
| 62.02712 d | 1432 | 2.52 | 5.243 | 14 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 16, 4.9σ; another planet's transit or a gap's edge?)) |
| 37.11653 d | 2294 | 0.566 | 5.208 | 26 | candidate |
| 7.400731 d | 1099 | 0.479 | 5.024 | 124 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

