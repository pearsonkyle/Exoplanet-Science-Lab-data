# Kepler-1834

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004665571 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-1834 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 235 | folded (SNR 19) | — | 0.01545 +0.00043 −0.00046 | 89.58 +0.28 −0.44 | 0.104 +0.107 −0.069 | 14.16 +0.29 −0.33 | 2.501 +0.048 −0.048 | 239 +14 −14 | ok, 217 windows |

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455693.49579 ± 0.00227, P 4.6030136 ± 0.0000248 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1834 b folded, Kepler](figures/Kepler-1834_b_kepler_fold.svg)

## Kepler-1834 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1394 | folded (SNR 26.4) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1492 transits folded at one period: T0 2455694.32112 ± 0.0011, P 0.7666894 ± 0.000002 d, 191 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1834 b, Kepler-1834 c subtracted; 51,648 points over 1459.45 d, white noise 379.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.430351 d | 391 | 0.762 | 11.46 | 0 | threshold (0 transits with data) |
| 18.86069 d | 430.7 | 0.792 | 9.59 | 0 | alias (0 transits with data) |
| 4.715181 d | 248.1 | 0.459 | 8.22 | 0 | alias (0 transits with data) |
| 93.52827 d | 476.4 | 1.93 | 7.532 | 12 | threshold (one transit deviates (epoch 11, 4.5σ; another planet's transit or a gap's edge?)) |
| 3.143455 d | 108.5 | 0.949 | 6.459 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

