# Kepler-1649

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137558813 | 8 | 2 min, 3 min | 119,430 | 2459391 to 2460559 |
| Kepler | kplr006444896 | 10 | 29 min | 37,462 | 2455372 to 2456424 |

## Kepler-1649 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 14.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455895.96784 ± 0.00115, P 8.6891181 ± 0.000033 d, 1380 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-1649 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 9.89) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455899.35945 ± 0.00113, P 19.5355418 ± 0.0000725 d, 1560 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1649 b, Kepler-1649 c subtracted; 119,029 points over 1168.55 d, white noise 43770 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.87378 d | 61660 | 0.32 | 6.345 | 3 | candidate |
| 78.94933 d | 48670 | 0.907 | 6.063 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 25.88361 d | 19730 | 1.16 | 5.883 | 8 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.593277 d | 13110 | 0.132 | 5.266 | 90 | alias (odd/even depths differ by 3.0σ) |
| 2.906421 d | 7402 | 0.748 | 5.234 | 71 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1649 b, Kepler-1649 c subtracted; 37,349 points over 1051.49 d, white noise 1661 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.231912 d | 1195 | 0.244 | 6.013 | 0 |  (0 transits with data) |
| 0.7229049 d | 504.8 | 0.123 | 5.714 | 0 |  (0 transits with data) |
| 6.183625 d | 814.8 | 0.394 | 5.651 | 0 |  (0 transits with data) |
| 7.717738 d | 375.8 | 2.24 | 5.483 | 96 | alias |
| 25.42697 d | 1304 | 0.577 | 5.327 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

