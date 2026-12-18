# Kepler-877

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159175206 | 4 | 2 min | 63,725 | 2460313 to 2460559 |
| Kepler | kplr009765975 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-877 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 34.8) | — | 0.02186 +0.00056 −0.00056 | 88.94 +0.18 −0.17 | 0.647 +0.058 −0.073 | 34.78 +2.46 −2.11 | 3.207 +0.073 −0.071 | 478 +25 −24 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455691.04506 ± 0.0028, P 18.4584657 ± 0.000122 d, 423 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-877 b folded, Kepler](figures/Kepler-877_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-877 b subtracted; 63,334 points over 246.343 d, white noise 16360 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.393743 d | 4928 | 0.488 | 5.539 | 25 | candidate |
| 1.358533 d | 1860 | 1.25 | 5.331 | 63 | candidate |
| 5.404069 d | 4441 | 0.827 | 5.084 | 15 | candidate |
| 15.34762 d | 3453 | 4.11 | 4.953 | 5 | candidate |
| 10.61086 d | 5591 | 1.24 | 4.939 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-877 b subtracted; 64,574 points over 1459.45 d, white noise 234.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.091173 d | 104.1 | 0.482 | 6.392 | 0 |  (0 transits with data) |
| 50.52819 d | 173.2 | 1.69 | 6.132 | 25 | candidate |
| 84.53469 d | 200.2 | 2.01 | 6.084 | 16 | candidate |
| 11.67108 d | 94.06 | 1.17 | 5.932 | 41 | candidate |
| 5.768975 d | 100.3 | 0.503 | 5.849 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

