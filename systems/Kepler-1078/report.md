# Kepler-1078

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007449541 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1078 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 456 | folded (SNR 22.8) | — | 0.01511 +0.00031 −0.00032 | 89.34 +0.45 −0.60 | 0.069 +0.063 −0.047 | 5.98 +0.11 −0.09 | 3.903 +0.058 −0.070 | 228 +10 −10 | ok, 452 windows |

Kepler: too shallow to time transit by transit; all 479 transits folded at one period: T0 2455695.66676 ± 0.00354, P 3.0072507 ± 0.0000253 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1078 b folded, Kepler](figures/Kepler-1078_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1078 b subtracted; 64,599 points over 1459.45 d, white noise 513.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.371678 d | 141.1 | 0.931 | 5.982 | 0 |  (0 transits with data) |
| 0.9262222 d | 117.2 | 0.215 | 5.172 | 0 |  (0 transits with data) |
| 1.458647 d | 89.87 | 0.572 | 5.143 | 0 |  (0 transits with data) |
| 1.905565 d | 99.11 | 0.575 | 4.984 | 0 |  (0 transits with data) |
| 1.607413 d | 98.01 | 0.501 | 4.949 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

