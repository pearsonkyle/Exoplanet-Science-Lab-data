# Kepler-1829

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299028577 | 8 | 2 min | 122,917 | 2460286 to 2460584 |
| Kepler | kplr012505654 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1829 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 183 | folded (SNR 22.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 279 transits folded at one period: T0 2455694.13883 ± 0.000714, P 5.1867428 ± 0.00000879 d, 550 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1829 b subtracted; 122,167 points over 298.536 d, white noise 24290 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.2502 d | 9596 | 0.844 | 6.393 | 11 | candidate |
| 32.58971 d | 10090 | 1.63 | 6.11 | 5 | candidate |
| 2.663262 d | 4827 | 0.472 | 5.791 | 64 | candidate |
| 0.5725412 d | 2648 | 0.31 | 5.57 | 298 | candidate |
| 3.101379 d | 3097 | 1.27 | 5.473 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1829 b subtracted; 64,590 points over 1459.45 d, white noise 451.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.729841 d | 138.3 | 0.43 | 5.637 | 0 |  (0 transits with data) |
| 1.277976 d | 87.52 | 0.474 | 5.573 | 0 |  (0 transits with data) |
| 1.706137 d | 124.1 | 0.309 | 5.495 | 0 |  (0 transits with data) |
| 1.364922 d | 88.44 | 0.483 | 5.47 | 0 |  (0 transits with data) |
| 1.061963 d | 102 | 0.288 | 5.459 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

