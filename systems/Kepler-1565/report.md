# Kepler-1565

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005644412 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1565 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 741 | folded (SNR 12.4) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 791 transits folded at one period: T0 2455805.33799 ± 0.00123, P 1.5381955 ± 0.00000527 d, 235 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1565 b subtracted; 54,669 points over 1238.54 d, white noise 627.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8570351 d | 258.7 | 6.9 | 22.19 | 1334 | residue (inconsistent depths: χ²/dof 2.5) |
| 1.935041 d | 291.7 | 11.6 | 21.01 | 593 | residue (inconsistent depths: χ²/dof 2.9) |
| 0.6974838 d | 210.3 | 6.44 | 19.5 | 1640 | threshold (inconsistent depths: χ²/dof 2.4) |
| 1.27642 d | 227.3 | 7.22 | 16.12 | 891 | threshold (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.589, 44% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 0.638311 d | 169.6 | 5.76 | 15.85 | 1787 | alias (inconsistent depths: χ²/dof 2.6; odd/even depths differ by 3.3σ (229 and 159 ppm): an eclipsing binary at 1.2766 d?; odd/even transits offset by -130.2 min (8.8σ): an eccentric eclipsing binary at 1.2766 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

