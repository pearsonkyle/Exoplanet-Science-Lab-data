# TOI-1750

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237099296 | 40 | 2 min | 610,082 | 2458683 to 2460636 |

## TOI-1750 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 79 | folded (SNR 28.2) | — | 0.03282 +0.00079 −0.00083 | 88.81 +0.23 −0.22 | 0.541 +0.067 −0.079 | 26.11 +1.47 −1.36 | 2.914 +0.049 −0.046 | 1077 +53 −54 | ok, 79 windows |

TESS: too shallow to time transit by transit; all 101 transits folded at one period: T0 2459663.83007 ± 0.00244, P 11.3372087 ± 0.0000491 d, 985 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 930.3 m/s, mass < 8.556 M Jup (95%), e held.

![TOI-1750 b folded, TESS](figures/TOI-1750_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1750 b subtracted; 607,459 points over 1952.65 d, white noise 2468 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.62036 d | 705.6 | 2.02 | 6.043 | 10 | candidate (inconsistent depths: χ²/dof 6.6) |
| 81.19168 d | 726.1 | 2.03 | 5.888 | 9 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 21, 4.8σ; another planet's transit or a gap's edge?)) |
| 44.81476 d | 448.1 | 2.13 | 5.184 | 17 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 39, 5.7σ; another planet's transit or a gap's edge?)) |
| 26.55029 d | 415.8 | 1.15 | 4.881 | 33 | candidate |
| 59.01849 d | 582.8 | 1.37 | 4.879 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

