# Kepler-1508

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170346081 | 4 | 2 min | 74,113 | 2460313 to 2460559 |
| Kepler | kplr005213404 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1508 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | not recovered (fold SNR 6.91) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.91; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1508 b subtracted; 73,788 points over 246.345 d, white noise 22800 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.8778 d | 10410 | 1.13 | 5.677 | 6 | candidate (single event: one transit carries 60% of the SNR²) |
| 4.644666 d | 5718 | 1.16 | 5.652 | 21 | candidate |
| 7.208078 d | 7941 | 0.648 | 5.412 | 16 | alias |
| 9.508939 d | 7430 | 1.03 | 5.279 | 11 | candidate (single event: one transit carries 56% of the SNR²) |
| 2.135059 d | 4948 | 0.481 | 4.977 | 47 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1508 b subtracted; 64,578 points over 1459.45 d, white noise 249.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.47444 d | 128.3 | 1.17 | 6.067 | 26 | candidate |
| 9.253185 d | 78.92 | 1.21 | 5.282 | 66 | candidate |
| 1.058304 d | 44.47 | 0.414 | 5.138 | 0 |  (0 transits with data) |
| 4.075218 d | 49.84 | 1.23 | 5.028 | 163 | candidate |
| 4.538081 d | 60.45 | 0.878 | 4.915 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

