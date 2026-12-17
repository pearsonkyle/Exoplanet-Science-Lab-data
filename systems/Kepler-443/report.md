# Kepler-443

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011757451 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-443 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-443 b subtracted; 64,602 points over 1459.45 d, white noise 741.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.91644 d | 439.2 | 1.65 | 5.952 | 38 | candidate |
| 8.696532 d | 366.8 | 0.571 | 5.673 | 0 |  (0 transits with data) |
| 14.88685 d | 337.1 | 1.03 | 5.581 | 7 | candidate |
| 7.58998 d | 256 | 0.857 | 5.379 | 0 |  (0 transits with data) |
| 33.8491 d | 419.5 | 1.35 | 5.347 | 29 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

