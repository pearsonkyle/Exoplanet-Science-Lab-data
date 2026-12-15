# Kepler-1469

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004271474 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1469 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 48 | folded (SNR 13.8) | — | 0.02610 +0.00119 −0.00130 | 88.94 +0.30 −0.25 | 0.674 +0.080 −0.127 | 36.71 +4.51 −3.70 | 3.524 +0.101 −0.133 | 681 +63 −66 | ok, 48 windows |

Kepler: too shallow to time transit by transit; all 58 transits folded at one period: T0 2455699.73541 ± 0.00301, P 21.8634581 ± 0.000156 d, 595 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1469 b folded, Kepler](figures/Kepler-1469_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1469 b subtracted; 51,632 points over 1459.45 d, white noise 694.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.257594 d | 142.8 | 25.4 | 14.98 | 137 | threshold (one transit deviates (epoch 76, -6.7σ; another planet's transit or a gap's edge?); odd/even transits offset by -333.8 min (8.2σ): an eccentric eclipsing binary at 16.5152 d?) |
| 16.51388 d | 135.8 | 32.1 | 11.44 | 70 | alias (secondary eclipse at phase 0.499, 96% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 4.129551 d | 90.74 | 18.5 | 11.41 | 271 | alias (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (150 and 30 ppm): an eclipsing binary at 8.2591 d?) |
| 87.45313 d | 498.6 | 10.7 | 10.35 | 13 | residue (inconsistent depths: χ²/dof 5.4; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (316 and 623 ppm): an eclipsing binary at 174.9063 d?) |
| 65.62237 d | 529.4 | 5.77 | 9.595 | 17 | residue (inconsistent depths: χ²/dof 5.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

