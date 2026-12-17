# Kepler-452

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272174474 | 9 | 30 min, 10 min, 2 min | 87,805 | 2458683 to 2460559 |
| Kepler | kplr008311864 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-452 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.04) | — | — | — | — | — | — | — | not run |
| Kepler | 4 | not recovered (fold SNR 5.86) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.86; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-452 b subtracted; 87,385 points over 1875.84 d, white noise 5023 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.21636 d | 117600 | 0.514 | 25.06 | 0 | threshold (0 transits with data) |
| 51.11957 d | 106900 | 0.512 | 24.91 | 0 | alias (0 transits with data) |
| 98.24346 d | 92130 | 0.332 | 22.9 | 0 | alias (0 transits with data) |
| 61.82673 d | 79220 | 0.59 | 21.96 | 0 |  (0 transits with data) |
| 95.75869 d | 66950 | 0.332 | 20.06 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-452 b subtracted; 65,010 points over 1470.42 d, white noise 123.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.35676 d | 41.55 | 0.99 | 6.249 | 3 | candidate |
| 0.7464028 d | 18.28 | 0.543 | 5.898 | 0 |  (0 transits with data) |
| 37.08109 d | 78.02 | 1.41 | 5.835 | 32 | candidate |
| 5.503116 d | 35.3 | 1.04 | 5.774 | 27 | candidate |
| 9.075274 d | 36.14 | 1.5 | 5.578 | 145 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

