# Kepler-947

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006786348 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-947 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 54 | folded (SNR 15.8) | — | 0.02504 +0.00096 −0.00096 | 88.36 +0.14 −0.13 | 0.847 +0.022 −0.027 | 29.61 +1.76 −1.62 | 4.011 +0.130 −0.123 | 627 +49 −47 | ok, 54 windows |

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455706.38487 ± 0.00324, P 26.9644223 ± 0.000207 d, 451 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-947 b folded, Kepler](figures/Kepler-947_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-947 b subtracted; 64,576 points over 1459.45 d, white noise 510 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.491185 d | 170.3 | 0.624 | 5.733 | 0 |  (0 transits with data) |
| 10.8597 d | 181.2 | 1.31 | 5.719 | 84 | alias |
| 7.979739 d | 219.2 | 0.63 | 5.672 | 0 |  (0 transits with data) |
| 12.37186 d | 175.2 | 1.49 | 5.562 | 104 | candidate |
| 12.80527 d | 230.2 | 0.814 | 5.38 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

