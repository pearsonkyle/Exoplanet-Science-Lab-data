# Lupus-TR-3

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 153091721 | 3 | 2 min | 48,989 | 2458629 to 2460095 |

## Lupus-TR-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 0.75) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.75; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Lupus-TR-3 b subtracted; 39,146 points over 1465.34 d, white noise 660100 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.809838 d | 250800 | 0.306 | 4.399 | 24 | unstable |
| 1.886177 d | 246700 | 0.188 | 4.229 | 37 | candidate |
| 3.402888 d | 186100 | 0.419 | 3.605 | 22 |  |
| 9.92187 d | 154900 | 1.54 | 3.466 | 8 |  (single event: one transit carries 51% of the SNR²) |
| 1.239311 d | 137200 | 0.284 | 3.458 | 56 |  |

![Periodogram, TESS](figures/residual_tess.svg)

