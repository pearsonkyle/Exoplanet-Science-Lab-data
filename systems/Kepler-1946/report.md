# Kepler-1946

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123451321 | 3 | 2 min | 47,942 | 2460313 to 2460533 |

## Kepler-1946 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1946 b subtracted; 47,617 points over 220.278 d, white noise 35630 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.50354 d | 19960 | 1.05 | 5.934 | 5 | candidate (single event: one transit carries 65% of the SNR²) |
| 10.40416 d | 17640 | 1.06 | 5.721 | 6 | candidate |
| 6.502196 d | 11070 | 1.54 | 5.603 | 11 | candidate |
| 8.944499 d | 13370 | 1.15 | 5.117 | 8 | candidate (single event: one transit carries 64% of the SNR²) |
| 13.35087 d | 15840 | 1.16 | 4.961 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

