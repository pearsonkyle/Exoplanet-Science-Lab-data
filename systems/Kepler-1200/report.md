# Kepler-1200

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008247771 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1200 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1192 | folded (SNR 19.6) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1281 transits folded at one period: T0 2455694.02203 ± 0.00131, P 1.1185497 ± 0.00000347 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1200 b subtracted; 64,583 points over 1459.41 d, white noise 515.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.11146 d | 118.2 | 0.306 | 5.594 | 0 |  (0 transits with data) |
| 5.427024 d | 96.02 | 2.28 | 5.594 | 248 | candidate |
| 0.8860813 d | 91.81 | 0.369 | 5.311 | 0 |  (0 transits with data) |
| 1.001847 d | 87 | 0.418 | 4.989 | 0 |  (0 transits with data) |
| 1.359735 d | 80.61 | 0.614 | 4.875 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

