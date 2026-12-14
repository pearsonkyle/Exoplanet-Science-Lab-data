# Kepler-1236

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007047363 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1236 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 46 | folded (SNR 12.7) | — | 0.02344 +0.00107 −0.00111 | 89.17 +0.13 −0.14 | 0.711 +0.061 −0.070 | 48.73 +4.00 −3.66 | 3.575 +0.160 −0.151 | 550 +51 −51 | ok, 45 windows |

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455694.88959 ± 0.0023, P 31.0571114 ± 0.00017 d, 521 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1236 b folded, Kepler](figures/Kepler-1236_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1236 b subtracted; 64,583 points over 1459.45 d, white noise 561.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.3686 d | 280 | 1.17 | 5.883 | 27 | candidate |
| 16.87095 d | 288.4 | 1 | 5.775 | 3 | candidate |
| 1.291812 d | 129.2 | 0.393 | 5.746 | 0 |  (0 transits with data) |
| 53.99084 d | 235.9 | 4.66 | 5.689 | 25 | candidate (one transit deviates (epoch 19, 5.7σ; another planet's transit or a gap's edge?)) |
| 12.91598 d | 222 | 1.33 | 5.689 | 68 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

