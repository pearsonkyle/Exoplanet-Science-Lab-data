# Kepler-825

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004275721 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-825 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 291 | folded (SNR 23.2) | — | 0.01209 +0.00039 −0.00045 | 87.57 +1.11 −0.75 | 0.420 +0.107 −0.182 | 9.88 +0.48 −0.47 | 2.671 +0.155 −0.081 | 146 +10 −11 | ok, 276 windows |

Kepler: too shallow to time transit by transit; all 311 transits folded at one period: T0 2455695.37293 ± 0.00233, P 3.7735987 ± 0.0000209 d, 152 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-825 b folded, Kepler](figures/Kepler-825_b_kepler_fold.svg)

## Kepler-825 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 132 | folded (SNR 24.6) | — | 0.01703 +0.00051 −0.00046 | 87.24 +0.23 −0.24 | 0.788 +0.027 −0.030 | 16.31 +0.88 −0.77 | 2.461 +0.069 −0.062 | 290 +18 −15 | ok, 119 windows |

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455695.99509 ± 0.00212, P 8.1818189 ± 0.0000411 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-825 c folded, Kepler](figures/Kepler-825_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-825 b, Kepler-825 c subtracted; 51,657 points over 1459.45 d, white noise 227.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.4397 d | 100.3 | 1.71 | 5.795 | 63 | alias |
| 3.815041 d | 66.15 | 0.903 | 5.742 | 0 |  (0 transits with data) |
| 3.1284 d | 63 | 0.711 | 5.411 | 0 |  (0 transits with data) |
| 0.7938419 d | 36.68 | 0.493 | 5.185 | 0 |  (0 transits with data) |
| 0.5482939 d | 31.78 | 0.443 | 5.105 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

