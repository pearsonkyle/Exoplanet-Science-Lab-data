# Kepler-1644

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279917005 | 10 | 2 min | 167,090 | 2459391 to 2460559 |
| Kepler | kplr010717220 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1644 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1644 b subtracted; 166,354 points over 1168.55 d, white noise 11190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.445636 d | 1367 | 9.19 | 14.21 | 167 | candidate |
| 2.887105 d | 1441 | 10.6 | 11.22 | 81 | alias (secondary eclipse at phase 0.485, 88% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 0.7218013 d | 860.6 | 6.44 | 10.64 | 333 | alias (odd/even depths differ by 8.6σ; odd/even depths differ by 7.8σ (376 and 1639 ppm): an eclipsing binary at 1.4436 d?) |
| 5.77409 d | 1469 | 11.2 | 8.503 | 42 | alias (secondary eclipse at phase 0.257, 88% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 4.35372 d | 1381 | 7.98 | 7.843 | 58 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1644 b subtracted; 50,204 points over 1459.45 d, white noise 230.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.443084 d | 418.2 | 8.41 | 24.31 | 736 | threshold (inconsistent depths: χ²/dof 2.4) |
| 0.7215635 d | 238.1 | 8.32 | 19.49 | 1473 | alias (inconsistent depths: χ²/dof 2.7; odd/even depths differ by 14.2σ; odd/even depths differ by 13.2σ (95 and 419 ppm): an eclipsing binary at 1.4431 d?; odd/even transits offset by 140.8 min (5.2σ): an eccentric eclipsing binary at 1.4431 d?) |
| 2.886149 d | 445.9 | 7.56 | 17.7 | 369 | alias (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.491, 94% of the transit's depth (SNR 16.6): a companion that bright is a star (eclipsing binary)) |
| 4.3292 d | 449.3 | 7.93 | 14.57 | 243 | alias (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.674, 93% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 5.772433 d | 472.6 | 8.71 | 14.22 | 189 | alias (inconsistent depths: χ²/dof 3.4; secondary eclipse at phase 0.241, 93% of the transit's depth (SNR 12.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

