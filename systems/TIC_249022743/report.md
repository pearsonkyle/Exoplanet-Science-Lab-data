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

**TESS:** TIC 249022743 b subtracted; 28,258 points over 2607.78 d, white noise 1331 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 116. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.34133 d | 299500 | 2.75 | 616.6 | 1 | threshold (1 transit with data) |
| 43.53885 d | 238900 | 2.77 | 588.5 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 58, -178.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 211.5σ; odd/even depths differ by 223.0σ (298315 and 104194 ppm): an eclipsing binary at 87.0777 d?; secondary eclipse at phase 0.993, 26% of the transit's depth (SNR 197.2): a companion that bright is a star (eclipsing binary)) |
| 28.64008 d | 170500 | 2.64 | 552.4 | 3 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 74595.0; odd/even depths differ by 23.8σ; odd/even depths differ by 14.6σ (167806 and 177475 ppm): an eclipsing binary at 57.2802 d?; secondary eclipse at phase 0.988, 41% of the transit's depth (SNR 278.5): a companion that bright is a star (eclipsing binary)) |
| 28.98663 d | 96670 | 2.17 | 413.1 | 4 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 93485.8; odd/even depths differ by 85.6σ; odd/even depths differ by 87.0σ (117985 and 77421 ppm): an eclipsing binary at 57.9733 d?; secondary eclipse at phase 0.503, 46% of the transit's depth (SNR 173.0): a companion that bright is a star (eclipsing binary)) |
| 41.38399 d | 123500 | 3.01 | 408.6 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 62, 347.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 460.8σ; odd/even depths differ by 461.0σ (1907 and 283171 ppm): an eclipsing binary at 82.7680 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

