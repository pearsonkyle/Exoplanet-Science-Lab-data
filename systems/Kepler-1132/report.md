# Kepler-1132

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010965588 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1132 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 19 | folded (SNR 14.5) | — | 0.02167 +0.00085 −0.00089 | 89.84 +0.11 −0.14 | 0.215 +0.159 −0.148 | 74.70 +2.84 −3.43 | 6.363 +0.198 −0.168 | 469 +38 −38 | ok, 19 windows |

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455663.93734 ± 0.00557, P 62.8913547 ± 0.000831 d, 480 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1132 b folded, Kepler](figures/Kepler-1132_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1132 b subtracted; 51,337 points over 1459.45 d, white noise 460.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.79563 d | 424.7 | 1.55 | 6.273 | 18 | unstable |
| 53.97125 d | 283.2 | 3.25 | 6.04 | 19 | candidate |
| 5.238357 d | 164.9 | 0.809 | 5.828 | 0 |  (0 transits with data) |
| 11.21157 d | 230.8 | 0.888 | 5.754 | 0 |  (0 transits with data) |
| 28.14532 d | 178 | 3.48 | 5.636 | 38 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

