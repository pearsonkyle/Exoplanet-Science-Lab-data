# Kepler-1420

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007216284 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1420 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 204 | folded (SNR 10.3) | — | 0.01459 +0.00077 −0.00076 | 88.49 +0.80 −0.54 | 0.433 +0.125 −0.226 | 16.30 +0.91 −0.86 | 2.850 +0.223 −0.141 | 213 +23 −22 | ok, 196 windows |

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455697.40195 ± 0.00281, P 6.6996370 ± 0.0000446 d, 183 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1420 b folded, Kepler](figures/Kepler-1420_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1420 b subtracted; 64,584 points over 1459.45 d, white noise 531.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9803383 d | 108.2 | 0.299 | 5.193 | 0 |  (0 transits with data) |
| 6.178276 d | 156.7 | 0.901 | 5.16 | 0 |  (0 transits with data) |
| 3.3436 d | 145.9 | 0.535 | 5.039 | 0 |  (0 transits with data) |
| 4.666366 d | 187 | 0.448 | 4.963 | 0 |  (0 transits with data) |
| 4.175181 d | 154.1 | 0.569 | 4.953 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

