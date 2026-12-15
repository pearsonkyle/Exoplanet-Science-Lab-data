# Kepler-1763

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138575125 | 9 | 30 min, 10 min, 2 min | 88,786 | 2458683 to 2460559 |
| Kepler | kplr005195172 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1763 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 158 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 724 | folded (SNR 18.8) | — | 0.00686 +0.00020 −0.00020 | 87.43 +1.70 −1.94 | 0.189 +0.136 −0.124 | 4.24 +0.14 −0.13 | 2.638 +0.087 −0.069 | 47 +3 −3 | ok, 668 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 778 transits folded at one period: T0 2455694.18848 ± 0.00221, P 1.4802917 ± 0.00000776 d, 49.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1763 b folded, Kepler](figures/Kepler-1763_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1763 b subtracted; 88,365 points over 1875.84 d, white noise 5460 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 54.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.97302 d | 391600 | 0.346 | 108.1 | 1 | threshold (1 transit with data) |
| 94.11436 d | 344800 | 0.346 | 103.3 | 1 | alias (1 transit with data) |
| 99.60118 d | 255000 | 0.346 | 88.14 | 1 | alias (1 transit with data) |
| 64.70586 d | 250300 | 0.346 | 86.25 | 1 | alias (1 transit with data) |
| 75.11935 d | 225500 | 0.346 | 83.07 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1763 b subtracted; 51,643 points over 1459.45 d, white noise 139.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.119255 d | 30.25 | 0.387 | 5.212 | 0 |  (0 transits with data) |
| 1.085365 d | 23.28 | 0.591 | 5.043 | 0 |  (0 transits with data) |
| 2.150368 d | 19.7 | 1.6 | 4.958 | 482 | alias |
| 0.5721029 d | 18.31 | 0.452 | 4.697 | 0 |  (0 transits with data) |
| 0.552273 d | 15.11 | 0.614 | 4.682 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

