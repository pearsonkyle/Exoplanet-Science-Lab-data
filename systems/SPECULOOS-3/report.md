# SPECULOOS-3

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 230741378 | 4 | 2 min, 3 min | 53,010 | 2459420 to 2460559 |

## SPECULOOS-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 130 | not recovered (fold SNR 5.47) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.47; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** SPECULOOS-3 b subtracted; 52,783 points over 1139.22 d, white noise 18370 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 7.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5071131 d | 9923 | 0.822 | 16 | 186 | threshold (inconsistent depths: χ²/dof 3.2; secondary eclipse at phase 0.169, 86% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 0.6764639 d | 10090 | 0.979 | 15.21 | 135 | unstable (inconsistent depths: χ²/dof 3.7; secondary eclipse at phase 0.875, 94% of the transit's depth (SNR 14.4): a companion that bright is a star (eclipsing binary)) |
| 0.5916337 d | 9077 | 0.861 | 13.84 | 160 | threshold (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.859, 98% of the transit's depth (SNR 13.7): a companion that bright is a star (eclipsing binary)) |
| 1.267781 d | 12930 | 0.888 | 13.79 | 74 | threshold (inconsistent depths: χ²/dof 3.3; secondary eclipse at phase 0.870, 92% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 0.7610185 d | 9782 | 0.795 | 12.78 | 124 | unstable (inconsistent depths: χ²/dof 3.0; secondary eclipse at phase 0.776, 90% of the transit's depth (SNR 11.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

