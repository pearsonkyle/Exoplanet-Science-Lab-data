# Kepler-1809

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122300177 | 4 | 2 min | 70,478 | 2460313 to 2460559 |
| Kepler | kplr005357545 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1809 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 4.25) | — | — | — | — | — | — | — | not run |
| Kepler | 353 | folded (SNR 23.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 383 transits folded at one period: T0 2455695.87434 ± 0.000879, P 3.7572746 ± 0.00000784 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1809 b subtracted; 70,110 points over 246.344 d, white noise 10550 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.62239 d | 6306 | 1.3 | 5.664 | 3 | candidate |
| 2.836519 d | 1910 | 1.17 | 5.596 | 37 | alias |
| 0.9339178 d | 1862 | 0.405 | 5.485 | 106 | alias |
| 1.776661 d | 1202 | 1.66 | 5.024 | 54 | candidate |
| 2.393611 d | 1521 | 1.31 | 4.993 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1809 b subtracted; 64,574 points over 1459.45 d, white noise 217.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.57694 d | 95.88 | 1.27 | 6.158 | 53 | candidate |
| 1.631136 d | 67.22 | 0.262 | 5.656 | 0 |  (0 transits with data) |
| 4.185995 d | 43.44 | 1.63 | 5.643 | 305 | candidate |
| 0.8664011 d | 33.17 | 0.525 | 5.457 | 0 |  (0 transits with data) |
| 0.8279198 d | 38.26 | 0.367 | 5.404 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

