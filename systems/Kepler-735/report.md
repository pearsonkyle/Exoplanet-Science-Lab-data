# Kepler-735

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164780824 | 3 | 2 min | 46,272 | 2460480 to 2460559 |
| Kepler | kplr009512687 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-735 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 51.5) | — | 0.03750 +0.00176 −0.00160 | 88.32 +0.11 −0.11 | 0.825 +0.031 −0.033 | 28.13 +1.09 −1.10 | 1.975 +0.106 −0.123 | 1406 +135 −118 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455698.76866 ± 0.00166, P 11.5151570 ± 0.0000455 d, 1220 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-735 b folded, Kepler](figures/Kepler-735_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-735 b subtracted; 46,018 points over 79.3177 d, white noise 24380 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 1.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.533288 d | 7688 | 2.28 | 11.76 | 124 | threshold (secondary eclipse at phase 0.505, 93% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 0.800091 d | 7660 | 2.39 | 9.73 | 82 | threshold (secondary eclipse at phase 0.311, 89% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 1.06654 d | 8298 | 2.2 | 8.837 | 64 | alias (secondary eclipse at phase 0.501, 86% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 1.333404 d | 8514 | 2.45 | 8.519 | 48 | threshold (secondary eclipse at phase 0.396, 90% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 1.600136 d | 8340 | 2.12 | 7.136 | 42 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-735 b subtracted; 64,568 points over 1459.41 d, white noise 394 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.42484 d | 421.1 | 1.43 | 6.826 | 19 | candidate |
| 7.564516 d | 85.02 | 3.31 | 6.109 | 174 | candidate |
| 4.646465 d | 100.7 | 1.39 | 5.832 | 229 | alias |
| 6.052623 d | 80.51 | 2.54 | 5.608 | 224 | candidate |
| 7.862893 d | 168.8 | 0.762 | 5.596 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

