# Kepler-1534

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008030339 | 8 | 29 min | 31,350 | 2455003 to 2456391 |

## Kepler-1534 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 116 | folded (SNR 11.6) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 128 transits folded at one period: T0 2455695.34283 ± 0.00194, P 5.7166520 ± 0.0000277 d, 376 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1534 b subtracted; 31,266 points over 1388.15 d, white noise 536.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Listed: 0.6524448 d (505.6 ppm, SNR 38.94, 953 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6524448 d | 505.6 | 1.53 | 38.94 | 953 | threshold (inconsistent depths: χ²/dof 2.1; odd/even depths differ by 12.3σ; odd/even depths differ by 12.4σ (667 and 345 ppm): an eclipsing binary at 1.3049 d?) |
| 1.304887 d | 698.1 | 1.4 | 36.63 | 395 | alias (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.498, 51% of the transit's depth (SNR 18.5): a companion that bright is a star (eclipsing binary)) |
| 2.609769 d | 707.4 | 1.32 | 26.06 | 164 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.501, 102% of the transit's depth (SNR 25.7): a companion that bright is a star (eclipsing binary)) |
| 1.957332 d | 515 | 1.54 | 23.09 | 322 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 6.1σ; odd/even depths differ by 6.2σ (654 and 380 ppm): an eclipsing binary at 3.9147 d?; secondary eclipse at phase 0.334, 96% of the transit's depth (SNR 22.0): a companion that bright is a star (eclipsing binary)) |
| 3.914655 d | 734.2 | 1.39 | 21.79 | 119 | alias (inconsistent depths: χ²/dof 2.8; odd/even transits offset by -6.2 min (3.2σ): an eccentric eclipsing binary at 7.8293 d?; secondary eclipse at phase 0.332, 94% of the transit's depth (SNR 21.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

