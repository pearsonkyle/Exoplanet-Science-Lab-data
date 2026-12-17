# Kepler-1932

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120496423 | 2 | 2 min | 32,483 | 2460480 to 2460533 |
| Kepler | kplr005773121 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1932 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 88 | not recovered (fold SNR 2.1) | — | — | — | — | — | — | — | not run |
| Kepler | 626 | folded (SNR 25.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2116 transits folded at one period: T0 2455678.00357 ± 0.000734, P 0.5241770 ± 9.34e-7 d, 178 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1932 b subtracted; 32,262 points over 53.2487 d, white noise 22290 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.459375 d | 8347 | 0.401 | 5.744 | 31 | candidate |
| 8.3155 d | 15210 | 0.607 | 5.721 | 6 | candidate |
| 0.6139676 d | 5801 | 0.226 | 4.595 | 73 | candidate |
| 0.7843598 d | 3761 | 0.663 | 4.511 | 57 | alias |
| 0.8040163 d | 1855 | 2.59 | 4.492 | 58 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1932 b subtracted; 49,991 points over 1426.41 d, white noise 363.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5556379 d | 54.45 | 4.51 | 14.53 | 1871 | unstable (inconsistent depths: χ²/dof 1.3) |
| 1.111255 d | 53.88 | 4.74 | 10.54 | 936 | alias (inconsistent depths: χ²/dof 1.4; secondary eclipse at phase 0.503, 96% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 0.9922476 d | 51.71 | 4.21 | 9.769 | 1045 | threshold (inconsistent depths: χ²/dof 1.6; secondary eclipse at phase 0.501, 86% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 1.488341 d | 58.2 | 4.44 | 9.35 | 692 | threshold (inconsistent depths: χ²/dof 1.4; secondary eclipse at phase 0.684, 82% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 1.666952 d | 59.37 | 4.6 | 9.258 | 622 | alias (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.671, 89% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

