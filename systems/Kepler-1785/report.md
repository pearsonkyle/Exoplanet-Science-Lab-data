# Kepler-1785

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010480915 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1785 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 57 | folded (SNR 24.6) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455690.03334 ± 0.00121, P 19.5856254 ± 0.0000564 d, 436 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1785 b subtracted; 51,553 points over 1459.45 d, white noise 199.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.20938 d | 104.9 | 1.37 | 5.088 | 33 | candidate |
| 19.2284 d | 115.1 | 0.806 | 4.979 | 0 |  (0 transits with data) |
| 7.62574 d | 61.14 | 1.09 | 4.817 | 30 | alias |
| 18.09751 d | 91.34 | 1.24 | 4.794 | 30 | unstable |
| 14.76031 d | 72.1 | 1.28 | 4.407 | 43 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

