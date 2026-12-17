# Kepler-1926

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008231667 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1926 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 27 | folded (SNR 15.1) | — | 0.05337 +0.02757 −0.01699 | 89.01 +0.15 −0.16 | 0.989 +0.036 −0.038 | 57.12 +8.38 −7.07 | 2.115 +0.270 −0.218 | 2848 +3703 −1525 | ok, 5 windows |

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455803.74231 ± 0.00173, P 42.8773108 ± 0.000207 d, 924 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1926 b folded, Kepler](figures/Kepler-1926_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1926 b subtracted; 54,765 points over 1238.54 d, white noise 545.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.43981 d | 368 | 1.2 | 6.308 | 39 | candidate |
| 4.016287 d | 190.5 | 0.713 | 5.995 | 0 |  (0 transits with data) |
| 30.27184 d | 209.8 | 4.05 | 5.823 | 38 | candidate (one transit deviates (epoch 25, 5.7σ; another planet's transit or a gap's edge?)) |
| 8.479673 d | 199.9 | 1.22 | 5.736 | 61 | candidate |
| 31.72363 d | 210.5 | 3.78 | 5.459 | 35 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

