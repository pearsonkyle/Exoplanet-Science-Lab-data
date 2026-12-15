# Kepler-1456

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158385035 | 3 | 2 min | 47,208 | 2460480 to 2460559 |
| Kepler | kplr008016691 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1456 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | folded (SNR 9.6) | — | 0.01503 +0.00079 −0.00082 | 89.56 +0.28 −0.25 | 0.315 +0.160 −0.201 | 40.70 +1.81 −1.82 | 3.258 +0.151 −0.159 | 226 +24 −24 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455804.13170 ± 0.00355, P 18.1376415 ± 0.00018 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1456 b folded, Kepler](figures/Kepler-1456_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1456 b subtracted; 46,951 points over 79.3178 d, white noise 30390 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.360068 d | 12650 | 0.69 | 5.661 | 11 | candidate |
| 1.198544 d | 7274 | 0.411 | 5.594 | 55 | candidate |
| 3.398312 d | 7482 | 1.07 | 5.551 | 20 | candidate |
| 6.574029 d | 13820 | 0.598 | 5.499 | 10 | candidate |
| 6.796196 d | 10250 | 1.06 | 5.439 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1456 b subtracted; 54,750 points over 1238.54 d, white noise 413.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.44462 d | 312.7 | 0.569 | 6.033 | 0 |  (0 transits with data) |
| 72.50571 d | 224.7 | 3.95 | 5.755 | 18 | residue |
| 2.171902 d | 141.1 | 0.359 | 5.695 | 0 |  (0 transits with data) |
| 8.195547 d | 176.1 | 0.777 | 5.478 | 0 |  (0 transits with data) |
| 3.617714 d | 135 | 0.594 | 5.47 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

