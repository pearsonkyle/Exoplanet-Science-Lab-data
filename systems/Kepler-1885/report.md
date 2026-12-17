# Kepler-1885

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158839043 | 3 | 2 min | 46,110 | 2460480 to 2460559 |
| Kepler | kplr010332213 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1885 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 537 | folded (SNR 16.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 571 transits folded at one period: T0 2455693.67493 ± 0.00095, P 2.5225747 ± 0.00000569 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1885 b subtracted; 45,842 points over 79.3181 d, white noise 16610 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.26019 d | 11310 | 1.36 | 6.039 | 3 | candidate (single event: one transit carries 77% of the SNR²) |
| 19.83189 d | 9060 | 1.43 | 6.016 | 4 | candidate |
| 18.58728 d | 8780 | 1.51 | 5.64 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 1.884726 d | 4683 | 0.529 | 5.409 | 33 | alias |
| 5.538191 d | 6428 | 0.756 | 5.336 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1885 b subtracted; 64,579 points over 1459.45 d, white noise 286.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.88752 d | 249.7 | 1.66 | 6.211 | 19 | candidate |
| 0.961101 d | 62.26 | 0.36 | 6.105 | 0 |  (0 transits with data) |
| 1.320189 d | 79.39 | 0.257 | 5.613 | 0 |  (0 transits with data) |
| 0.8033147 d | 36.24 | 0.737 | 5.544 | 0 |  (0 transits with data) |
| 1.272381 d | 45.19 | 0.732 | 5.457 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

