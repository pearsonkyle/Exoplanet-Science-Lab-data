# Kepler-1793

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005705819 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1793 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 156 | folded (SNR 27.1) | — | 0.02313 +0.00074 −0.00066 | 89.37 +0.46 −0.62 | 0.228 +0.198 −0.166 | 20.44 +1.47 −1.24 | 3.220 +0.174 −0.173 | 535 +35 −30 | ok, 150 windows |

Kepler: too shallow to time transit by transit; all 165 transits folded at one period: T0 2455691.44188 ± 0.00252, P 8.7799820 ± 0.0000524 d, 583 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1793 b folded, Kepler](figures/Kepler-1793_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1793 b subtracted; 64,585 points over 1459.45 d, white noise 569.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.200991 d | 166.3 | 1.3 | 5.698 | 122 | candidate |
| 1.800022 d | 133 | 0.441 | 5.289 | 0 |  (0 transits with data) |
| 5.408518 d | 156.5 | 0.932 | 5.263 | 0 |  (0 transits with data) |
| 2.699383 d | 88.25 | 1.36 | 5.058 | 371 | candidate |
| 0.6947934 d | 77.36 | 0.474 | 5.034 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

