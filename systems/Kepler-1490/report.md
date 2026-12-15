# Kepler-1490

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007131760 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1490 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 15 | folded (SNR 12.4) | — | 0.02657 +0.00112 −0.00136 | 89.56 +0.05 −0.04 | 0.786 +0.036 −0.066 | 101.35 +5.42 −4.86 | 4.574 +0.491 −0.223 | 706 +61 −71 | ok, 15 windows |

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455736.07748 ± 0.00365, P 92.4364234 ± 0.000801 d, 534 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1490 b folded, Kepler](figures/Kepler-1490_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1490 b subtracted; 64,561 points over 1459.41 d, white noise 422.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.07076 d | 411.8 | 1.76 | 7.012 | 18 | candidate |
| 78.94642 d | 372.7 | 2.16 | 6.666 | 17 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 8.0) |
| 75.27441 d | 363.5 | 2.12 | 6.537 | 17 | candidate |
| 63.66384 d | 315.6 | 2.38 | 6.364 | 19 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 16, 7.4σ; another planet's transit or a gap's edge?)) |
| 64.41097 d | 265.2 | 3.06 | 6.337 | 21 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 1, 8.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

