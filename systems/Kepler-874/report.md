# Kepler-874

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271347296 | 2 | 2 min | 36,548 | 2460507 to 2460559 |

## Kepler-874 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.28) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.28; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-874 b subtracted; 36,398 points over 52.6539 d, white noise 20550 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.483 d | 15090 | 1.64 | 5.443 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 10.58466 d | 8766 | 1.42 | 5.27 | 5 | candidate |
| 21.14023 d | 14400 | 1.27 | 5.222 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 9.257612 d | 8754 | 1.14 | 5.174 | 6 | alias |
| 4.62913 d | 6251 | 1.16 | 5.166 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

