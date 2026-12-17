# Kepler-901

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122712179 | 4 | 2 min | 72,323 | 2460313 to 2460559 |
| Kepler | kplr005617854 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-901 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| Kepler | 384 | folded (SNR 47.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 410 transits folded at one period: T0 2455693.15171 ± 0.00123, P 3.5174908 ± 0.0000102 d, 456 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-901 b subtracted; 71,914 points over 246.344 d, white noise 13730 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.75551 d | 7748 | 0.581 | 6.315 | 10 | candidate |
| 19.32751 d | 6010 | 1.78 | 5.953 | 5 | candidate |
| 6.464098 d | 2292 | 3.03 | 5.514 | 16 | candidate |
| 21.98492 d | 4380 | 2.13 | 5.218 | 6 | candidate |
| 2.020347 d | 2431 | 0.784 | 5.024 | 49 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-901 b subtracted; 64,583 points over 1459.45 d, white noise 254.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.509487 d | 83.02 | 0.605 | 5.816 | 0 |  (0 transits with data) |
| 1.523249 d | 38.35 | 1.12 | 5.527 | 243 | candidate |
| 3.201373 d | 78.95 | 0.536 | 5.425 | 0 |  (0 transits with data) |
| 2.997553 d | 63.43 | 0.748 | 5.348 | 0 |  (0 transits with data) |
| 1.576114 d | 52.69 | 0.565 | 5.335 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

