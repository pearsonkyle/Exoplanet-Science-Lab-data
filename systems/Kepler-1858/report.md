# Kepler-1858

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009832208 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1858 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 15 | folded (SNR 11.9) | — | 0.02256 +0.00121 −0.00117 | 89.76 +0.13 −0.09 | 0.419 +0.134 −0.212 | 100.27 +4.66 −4.54 | 6.264 +0.327 −0.384 | 509 +56 −51 | ok, 15 windows |

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455664.02283 ± 0.00499, P 88.0709594 ± 0.00104 d, 526 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1858 b folded, Kepler](figures/Kepler-1858_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1858 b subtracted; 64,585 points over 1459.45 d, white noise 525 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6869248 d | 65.04 | 1.6 | 8.447 | 1879 | threshold (secondary eclipse at phase 0.340, 89% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 1.144872 d | 82.14 | 1.4 | 7.778 | 952 | threshold |
| 1.373859 d | 82.09 | 1.68 | 7.729 | 949 | alias |
| 0.9159215 d | 67.58 | 1.61 | 7.646 | 1414 | threshold |
| 1.831843 d | 89.86 | 1.64 | 7.228 | 705 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

