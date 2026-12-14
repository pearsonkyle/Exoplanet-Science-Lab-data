# Kepler-1292

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164830162 | 3 | 2 min | 47,788 | 2460480 to 2460559 |
| Kepler | kplr008081905 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1292 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 343 | folded (SNR 15) | — | 0.01595 +0.00072 −0.00084 | 87.93 +1.29 −1.22 | 0.358 +0.176 −0.217 | 9.79 +0.68 −0.65 | 2.380 +0.168 −0.110 | 255 +24 −26 | ok, 203 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 374 transits folded at one period: T0 2455803.75266 ± 0.00192, P 3.2764875 ± 0.0000183 d, 261 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1292 b folded, Kepler](figures/Kepler-1292_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1292 b subtracted; 47,517 points over 79.3176 d, white noise 53260 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.144597 d | 15690 | 1.07 | 5.477 | 13 | candidate |
| 2.843065 d | 14560 | 0.663 | 5.41 | 22 | candidate |
| 2.99024 d | 18480 | 0.411 | 5.348 | 22 | candidate |
| 2.22185 d | 10760 | 0.856 | 5.329 | 31 | candidate |
| 1.998336 d | 15990 | 0.35 | 5.197 | 32 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1292 b subtracted; 54,779 points over 1238.54 d, white noise 602.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.314344 d | 167.5 | 0.315 | 5.738 | 0 |  (0 transits with data) |
| 4.141165 d | 163.4 | 0.885 | 5.263 | 0 |  (0 transits with data) |
| 2.07052 d | 150.5 | 0.472 | 5.12 | 0 |  (0 transits with data) |
| 2.376778 d | 122.1 | 0.766 | 4.884 | 0 |  (0 transits with data) |
| 0.8877546 d | 111 | 0.344 | 4.874 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

