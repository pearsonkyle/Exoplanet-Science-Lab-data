# Kepler-1963

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272597196 | 9 | 30 min, 10 min, 2 min | 81,973 | 2458683 to 2460559 |
| Kepler | kplr010220837 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1963 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 113 | not recovered (fold SNR 3.93) | — | — | — | — | — | — | — | not run |
| Kepler | 544 | folded (SNR 11.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 587 transits folded at one period: T0 2455694.50499 ± 0.00134, P 1.9622979 ± 0.00000622 d, 54.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1963 b subtracted; 81,538 points over 1875.84 d, white noise 8935 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.54777 d | 817100 | 0.277 | 106.8 | 0 | residue (0 transits with data) |
| 84.23281 d | 813300 | 0.331 | 106.8 | 0 | residue (0 transits with data) |
| 38.29185 d | 414100 | 0.277 | 75.65 | 0 | residue (0 transits with data) |
| 31.72754 d | 282900 | 0.277 | 62.87 | 0 | residue (0 transits with data) |
| 69.4056 d | 220500 | 0.277 | 55.13 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1963 b subtracted; 51,556 points over 1459.45 d, white noise 170.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.90306 d | 114.3 | 2.26 | 5.61 | 20 | candidate |
| 91.87131 d | 179.4 | 1.57 | 5.198 | 9 | alias |
| 38.90953 d | 77.71 | 2.36 | 4.736 | 28 | candidate |
| 9.775396 d | 62.83 | 0.904 | 4.593 | 0 |  (0 transits with data) |
| 15.00616 d | 65.93 | 1.14 | 4.458 | 21 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

