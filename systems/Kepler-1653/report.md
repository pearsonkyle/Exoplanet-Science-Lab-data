# Kepler-1653

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005977470 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1653 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | not recovered (fold SNR 6.99) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.99; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1653 b subtracted; 64,583 points over 1459.45 d, white noise 456.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.73038 d | 271.8 | 1.36 | 5.575 | 32 | candidate |
| 18.44763 d | 184.1 | 1.57 | 5.477 | 73 | candidate |
| 24.80444 d | 243.7 | 1.16 | 5.438 | 23 | candidate |
| 70.94085 d | 335.8 | 2.11 | 5.375 | 16 | candidate |
| 10.96268 d | 184.4 | 0.847 | 5.178 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

