# TIC 249022743

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 249022743 | 3 | 30 min, 10 min, 3 min | 28,714 | 2458438 to 2461046 |

## TIC 249022743 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 19.3) | — | 0.08258 +0.00088 −0.00081 | 82.94 +0.24 −0.20 | 0.866 +0.006 −0.007 | 7.04 +0.18 −0.15 | 1.604 +0.023 −0.022 | 6820 +146 −134 | ok, 45 windows |

TESS: too shallow to time transit by transit; all 51 transits folded at one period: T0 2459742.16995 ± 0.00241, P 2.2571968 ± 0.00000724 d, 1250 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 1893 m/s, mass < 13.08 M Jup (95%), e held.

![TIC 249022743 b folded, TESS](figures/TIC_249022743_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 249022743 b subtracted; 28,259 points over 2607.78 d, white noise 1330 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 120. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.34199 d | 302800 | 2.78 | 643.7 | 1 | threshold (1 transit with data) |
| 43.53802 d | 241500 | 2.77 | 612.2 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 58, -186.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 223.9σ; odd/even depths differ by 228.2σ (303256 and 111668 ppm): an eclipsing binary at 87.0760 d?; secondary eclipse at phase 0.993, 24% of the transit's depth (SNR 186.7): a companion that bright is a star (eclipsing binary)) |
| 28.64011 d | 178400 | 2.64 | 579.3 | 3 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 80176.7; odd/even depths differ by 29.8σ; odd/even depths differ by 17.2σ (174483 and 185802 ppm): an eclipsing binary at 57.2802 d?; secondary eclipse at phase 0.988, 40% of the transit's depth (SNR 287.7): a companion that bright is a star (eclipsing binary)) |
| 41.38472 d | 134800 | 2.77 | 431.2 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 62, 356.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 477.2σ; odd/even depths differ by 478.1σ (2094 and 303253 ppm): an eclipsing binary at 82.7694 d?) |
| 28.98663 d | 99040 | 2.17 | 424.8 | 4 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 97586.9; odd/even depths differ by 94.9σ; odd/even depths differ by 99.9σ (123961 and 77552 ppm): an eclipsing binary at 57.9733 d?; secondary eclipse at phase 0.503, 43% of the transit's depth (SNR 158.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)
