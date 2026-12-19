# TOI-1860

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 202426247 | 14 | 2 min, 3 min | 201,801 | 2458683 to 2460533 |

## TOI-1860 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 275 | not recovered (fold SNR 6.53) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.53; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1860 b subtracted; 200,861 points over 1849.78 d, white noise 420.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.11194 d | 2668 | 8.85 | 10 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 99.59885 d | 1707 | 8.2 | 7.968 | 5 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 10.4) |
| 0.8585051 d | 215.1 | 6.29 | 7.922 | 352 | threshold (inconsistent depths: χ²/dof 2.0) |
| 96.90501 d | 2300 | 12.5 | 7.852 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 40.25439 d | 1275 | 6.67 | 7.647 | 8 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 15.3) |

![Periodogram, TESS](figures/residual_tess.svg)

