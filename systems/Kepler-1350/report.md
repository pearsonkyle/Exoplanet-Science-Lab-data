# Kepler-1350

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158664221 | 8 | 2 min | 132,499 | 2459391 to 2460559 |
| Kepler | kplr009823519 | 7 | 29 min | 24,350 | 2455568 to 2456424 |

## Kepler-1350 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | folded (SNR 36.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455996.98690 ± 0.00151, P 4.4968609 ± 0.0000275 d, 1660 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Kepler-1350 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 103 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 285 | folded (SNR 24.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 318 transits folded at one period: T0 2455996.11954 ± 0.00116, P 1.7667878 ± 0.00000832 d, 807 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1350 b, Kepler-1350 c subtracted; 131,938 points over 1168.55 d, white noise 49650 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.91144 d | 16170 | 5.88 | 6.744 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 78.40519 d | 37690 | 0.69 | 6.036 | 3 | candidate |
| 3.645006 d | 10750 | 0.459 | 5.441 | 51 | candidate |
| 13.27518 d | 20400 | 0.408 | 4.897 | 14 | candidate |
| 17.40275 d | 12020 | 1.2 | 4.802 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1350 b, Kepler-1350 c subtracted; 24,269 points over 855.577 d, white noise 824.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.77202 d | 1447 | 1.19 | 6.346 | 3 | candidate |
| 36.52571 d | 861.3 | 1.15 | 5.818 | 5 | alias |
| 65.6622 d | 1793 | 0.914 | 5.74 | 0 |  (0 transits with data) |
| 5.118521 d | 422.8 | 0.675 | 5.571 | 0 |  (0 transits with data) |
| 6.014868 d | 266.2 | 1.65 | 4.932 | 82 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

