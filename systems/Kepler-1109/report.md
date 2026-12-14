# Kepler-1109

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004262581 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1109 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 33 | folded (SNR 22) | — | 0.01725 +0.00057 −0.00050 | 89.54 +0.32 −0.33 | 0.365 +0.197 −0.243 | 45.05 +2.79 −4.93 | 6.066 +0.109 −0.098 | 298 +20 −17 | ok, 33 windows |

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455709.75604 ± 0.00531, P 37.6465683 ± 0.000474 d, 285 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1109 b folded, Kepler](figures/Kepler-1109_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1109 b subtracted; 64,565 points over 1459.45 d, white noise 233.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.59132 d | 122.2 | 1.05 | 5.82 | 11 | candidate |
| 44.79267 d | 136.2 | 1.83 | 5.747 | 33 | candidate |
| 1.331776 d | 44.74 | 0.524 | 5.54 | 0 |  (0 transits with data) |
| 19.47729 d | 112.3 | 1.27 | 5.515 | 39 | candidate |
| 34.51609 d | 138 | 1.42 | 5.471 | 34 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

