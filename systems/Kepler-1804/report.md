# Kepler-1804

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008591173 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1804 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 111 | folded (SNR 11.2) | — | 0.01639 +0.00086 −0.00094 | 89.35 +0.40 −0.35 | 0.346 +0.164 −0.206 | 30.08 +1.42 −1.49 | 2.948 +0.165 −0.157 | 269 +29 −30 | ok, 107 windows |

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455699.63761 ± 0.00209, P 12.2886740 ± 0.0000609 d, 322 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1804 b folded, Kepler](figures/Kepler-1804_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1804 b subtracted; 64,545 points over 1459.45 d, white noise 304.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.623924 d | 114.7 | 41.9 | 16.26 | 252 | threshold (inconsistent depths: χ²/dof 2.6; odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (147 and 88 ppm): an eclipsing binary at 11.2478 d?; odd/even transits offset by -496.8 min (3.3σ): an eccentric eclipsing binary at 11.2478 d?) |
| 11.27504 d | 124.7 | 52.8 | 13.96 | 124 | threshold (inconsistent depths: χ²/dof 2.8) |
| 16.87403 d | 144.4 | 43.2 | 11.78 | 82 | alias (inconsistent depths: χ²/dof 2.8; odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (196 and 100 ppm): an eclipsing binary at 33.7481 d?; secondary eclipse at phase 0.302, 72% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 33.74246 d | 186.9 | 49.9 | 11.5 | 41 | alias (inconsistent depths: χ²/dof 3.4; secondary eclipse at phase 0.318, 64% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 22.56829 d | 189.1 | 26.5 | 10.6 | 63 | alias (inconsistent depths: χ²/dof 5.0; secondary eclipse at phase 0.497, 74% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

