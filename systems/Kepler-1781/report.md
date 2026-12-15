# Kepler-1781

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006862721 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1781 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 273 | folded (SNR 27.1) | — | 0.02805 +0.00367 −0.00305 | 87.74 +0.77 −0.61 | 0.657 +0.171 −0.204 | 16.79 +0.99 −0.97 | 1.778 +0.233 −0.397 | 787 +219 −162 | ok, 11 windows |

Kepler: too shallow to time transit by transit; all 297 transits folded at one period: T0 2455693.95200 ± 0.00177, P 4.8875337 ± 0.0000205 d, 517 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1781 b folded, Kepler](figures/Kepler-1781_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1781 b subtracted; 64,546 points over 1459.45 d, white noise 516 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.35229 d | 408.7 | 8.46 | 11.94 | 20 | threshold (inconsistent depths: χ²/dof 13.0; secondary eclipse at phase 0.134, 75% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 83.08432 d | 449.8 | 7.45 | 11.34 | 17 | threshold (inconsistent depths: χ²/dof 14.2; secondary eclipse at phase 0.883, 78% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 9.129216 d | 82.79 | 22.8 | 10.73 | 154 | threshold (inconsistent depths: χ²/dof 2.1; odd/even transits offset by 515.5 min (5.5σ): an eccentric eclipsing binary at 18.2584 d?) |
| 41.54274 d | 274.3 | 7.28 | 9.437 | 33 | alias (inconsistent depths: χ²/dof 8.9; odd/even depths differ by 6.5σ; odd/even depths differ by 6.2σ (93 and 454 ppm): an eclipsing binary at 83.0855 d?) |
| 36.67293 d | 232.8 | 8.04 | 8.948 | 38 | alias (inconsistent depths: χ²/dof 8.1; odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (412 and 21 ppm): an eclipsing binary at 73.3459 d?; secondary eclipse at phase 0.266, 88% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

