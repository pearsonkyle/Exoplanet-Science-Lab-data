# Kepler-1832

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269263219 | 4 | 2 min | 74,214 | 2460313 to 2460559 |
| Kepler | kplr007987866 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1832 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 2.22) | — | — | — | — | — | — | — | not run |
| Kepler | 422 | folded (SNR 17.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 459 transits folded at one period: T0 2455694.85012 ± 0.00124, P 3.1388020 ± 0.0000092 d, 156 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1832 b subtracted; 73,892 points over 246.344 d, white noise 15070 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.3453 d | 6087 | 0.509 | 5.956 | 18 | candidate |
| 1.221433 d | 2844 | 0.433 | 5.523 | 84 | candidate |
| 1.767124 d | 2862 | 0.58 | 5.392 | 59 | candidate |
| 1.133986 d | 2673 | 0.389 | 5.123 | 92 | candidate |
| 2.440648 d | 2551 | 0.856 | 5.042 | 44 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1832 b subtracted; 64,559 points over 1459.45 d, white noise 269.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.494917 d | 98.23 | 0.792 | 5.441 | 0 |  (0 transits with data) |
| 2.905463 d | 88.91 | 0.354 | 5.315 | 0 |  (0 transits with data) |
| 2.501318 d | 65.89 | 0.55 | 5.268 | 0 |  (0 transits with data) |
| 1.382528 d | 47.36 | 0.553 | 5.101 | 0 |  (0 transits with data) |
| 2.316932 d | 78.27 | 0.346 | 5.057 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

