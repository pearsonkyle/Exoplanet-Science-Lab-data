# Kepler-1944

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184554636 | 4 | 2 min | 72,864 | 2460313 to 2460559 |
| Kepler | kplr004078311 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1944 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 15.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455695.37549 ± 0.0015, P 9.8425519 ± 0.000035 d, 509 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1944 b subtracted; 72,534 points over 246.345 d, white noise 57140 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.816016 d | 15940 | 0.936 | 6.013 | 20 | candidate |
| 1.213727 d | 9151 | 0.666 | 5.905 | 83 | candidate |
| 21.43922 d | 19360 | 2.61 | 5.476 | 4 | candidate (single event: one transit carries 64% of the SNR²) |
| 0.595316 d | 7872 | 0.341 | 5.179 | 167 | candidate |
| 3.365455 d | 8548 | 1.53 | 5.126 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1944 b subtracted; 51,635 points over 1459.45 d, white noise 565.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.00594 d | 320.3 | 1.73 | 5.688 | 36 | candidate |
| 1.378595 d | 126.9 | 0.485 | 5.578 | 0 |  (0 transits with data) |
| 2.92694 d | 165.3 | 0.61 | 5.542 | 0 |  (0 transits with data) |
| 2.739233 d | 153.3 | 0.657 | 5.528 | 0 |  (0 transits with data) |
| 1.760363 d | 193.5 | 0.257 | 5.473 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

