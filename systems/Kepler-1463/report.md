# Kepler-1463

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006615511 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1463 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 46 | folded (SNR 8.79) | — | 0.01686 +0.00091 −0.00102 | 88.68 +0.26 −0.23 | 0.661 +0.065 −0.101 | 28.68 +2.24 −1.93 | 5.179 +0.265 −0.237 | 284 +32 −33 | ok, 46 windows |

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455816.29443 ± 0.00598, P 25.1590259 ± 0.000421 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1463 b folded, Kepler](figures/Kepler-1463_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1463 b subtracted; 54,795 points over 1238.54 d, white noise 515 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.5316 d | 529.6 | 1.52 | 5.868 | 13 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 13, 7.3σ; another planet's transit or a gap's edge?)) |
| 8.982484 d | 244.5 | 0.75 | 5.801 | 0 |  (0 transits with data) |
| 17.62693 d | 324.3 | 0.796 | 5.626 | 0 |  (0 transits with data) |
| 7.904822 d | 183.8 | 1.03 | 5.438 | 10 | candidate |
| 13.11149 d | 152.6 | 2.43 | 5.388 | 85 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

