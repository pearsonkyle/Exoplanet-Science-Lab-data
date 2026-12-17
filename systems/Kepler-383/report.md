# Kepler-383

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003234598 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-383 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 101 | folded (SNR 17.3) | — | 0.01772 +0.00134 −0.00080 | 89.11 +0.62 −0.90 | 0.426 +0.266 −0.284 | 27.39 +2.55 −5.42 | 3.337 +0.094 −0.117 | 314 +49 −28 | ok, 100 windows |

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455699.97899 ± 0.00245, P 12.9048555 ± 0.0000751 d, 325 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-383 b folded, Kepler](figures/Kepler-383_b_kepler_fold.svg)

## Kepler-383 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 44 | folded (SNR 10.6) | — | 0.01704 +0.00146 −0.00110 | 89.42 +0.41 −0.48 | 0.534 +0.228 −0.350 | 51.84 +8.56 −11.41 | 3.966 +0.210 −0.177 | 291 +52 −36 | ok, 44 windows |

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455690.69908 ± 0.00374, P 31.2012477 ± 0.000277 d, 259 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-383 c folded, Kepler](figures/Kepler-383_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-383 b, Kepler-383 c subtracted; 64,573 points over 1459.45 d, white noise 400.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.61084 d | 259.8 | 2.91 | 6.034 | 19 | candidate |
| 34.18783 d | 191.2 | 2.46 | 5.987 | 40 | candidate |
| 7.153474 d | 122.3 | 1.24 | 5.859 | 94 | candidate |
| 7.391647 d | 155.7 | 0.738 | 5.646 | 0 |  (0 transits with data) |
| 0.6694699 d | 84.58 | 0.201 | 5.306 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

