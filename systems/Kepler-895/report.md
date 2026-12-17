# Kepler-895

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299217801 | 7 | 2 min | 106,989 | 2460286 to 2460584 |
| Kepler | kplr012506770 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-895 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.5) | — | — | — | — | — | — | — | not run |
| Kepler | 475 | folded (SNR 19.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 514 transits folded at one period: T0 2455693.54846 ± 0.00125, P 2.8062542 ± 0.0000083 d, 491 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-895 b subtracted; 106,342 points over 298.536 d, white noise 48620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.974025 d | 7794 | 0.27 | 5.798 | 147 | candidate |
| 4.948928 d | 12190 | 0.503 | 5.654 | 31 | candidate |
| 0.9975485 d | 7271 | 0.296 | 5.633 | 148 | candidate |
| 6.731331 d | 9014 | 1.55 | 5.586 | 18 | candidate |
| 0.8591468 d | 5303 | 0.479 | 5.581 | 168 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-895 b subtracted; 64,607 points over 1459.45 d, white noise 885.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.05545 d | 536 | 0.923 | 5.62 | 0 |  (0 transits with data) |
| 1.119574 d | 229.4 | 0.198 | 5.279 | 0 |  (0 transits with data) |
| 0.6130432 d | 168.4 | 0.223 | 5.27 | 0 |  (0 transits with data) |
| 2.350819 d | 95.54 | 2.23 | 5.112 | 567 | alias |
| 1.334986 d | 117.2 | 0.831 | 5.033 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

