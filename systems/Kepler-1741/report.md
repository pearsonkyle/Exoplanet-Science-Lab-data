# Kepler-1741

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137689252 | 7 | 2 min, 3 min | 108,165 | 2459391 to 2460559 |
| Kepler | kplr004061149 | 22 | 29 min, 59 s | 456,863 | 2454965 to 2456424 |

## Kepler-1741 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 464 | folded (SNR 18.9) | — | 0.02218 +0.00148 −0.00155 | 87.47 +0.83 −0.75 | 0.683 +0.093 −0.158 | 15.43 +2.34 −1.86 | 1.039 +0.059 −0.057 | 492 +68 −66 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 497 transits folded at one period: T0 2455694.05213 ± 0.00088, P 2.7575837 ± 0.00000576 d, 452 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1741 b folded, Kepler](figures/Kepler-1741_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1741 b subtracted; 107,826 points over 1168.55 d, white noise 45100 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9702365 d | 3744 | 2.74 | 8.361 | 189 | threshold |
| 1.295865 d | 4858 | 1.98 | 7.884 | 139 | threshold |
| 0.6467144 d | 3218 | 2.21 | 7.848 | 285 | threshold |
| 1.940472 d | 4223 | 2.67 | 6.583 | 95 | alias |
| 2.586587 d | 5224 | 2.29 | 6.507 | 70 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1741 b subtracted; 455,927 points over 1459.45 d, white noise 756.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6676717 d | 151.9 | 0.217 | 6.005 | 419 | alias |
| 2.614666 d | 111.4 | 1.38 | 5.592 | 409 | alias |
| 2.229964 d | 183.2 | 0.436 | 5.588 | 127 | candidate |
| 3.737382 d | 107.8 | 2.07 | 5.533 | 343 | alias |
| 1.733747 d | 182.4 | 0.327 | 5.419 | 159 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

