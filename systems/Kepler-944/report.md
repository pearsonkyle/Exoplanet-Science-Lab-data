# Kepler-944

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006869184 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-944 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 32 | folded (SNR 20.8) | — | 0.02793 +0.00090 −0.00081 | 89.17 +0.11 −0.09 | 0.710 +0.043 −0.058 | 48.89 +3.19 −2.52 | 5.032 +0.142 −0.164 | 780 +51 −44 | ok, 31 windows |

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455705.96152 ± 0.00415, P 43.3170995 ± 0.000427 d, 682 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-944 b folded, Kepler](figures/Kepler-944_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-944 b subtracted; 64,564 points over 1459.39 d, white noise 498 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9944721 d | 94.9 | 0.403 | 5.571 | 0 |  (0 transits with data) |
| 1.628902 d | 116.6 | 0.431 | 5.535 | 0 |  (0 transits with data) |
| 1.998172 d | 134.3 | 0.391 | 5.49 | 0 |  (0 transits with data) |
| 1.279208 d | 113.6 | 0.34 | 5.405 | 0 |  (0 transits with data) |
| 14.09363 d | 185 | 1.39 | 5.324 | 74 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

