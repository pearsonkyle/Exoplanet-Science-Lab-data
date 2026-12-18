# TIC 178172313

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178172313 | 5 | 30 min, 2 min, 3 min | 56,677 | 2458386 to 2460988 |

## TIC 178172313 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | folded (SNR 12) | — | 0.02716 +0.00138 −0.00142 | 87.08 +0.54 −0.47 | 0.668 +0.062 −0.099 | 13.02 +0.95 −0.79 | 2.011 +0.114 −0.107 | 738 +77 −75 | ok, 30 windows |

TESS: too shallow to time transit by transit; all 39 transits folded at one period: T0 2459687.28606 ± 0.00187, P 4.3731275 ± 0.0000109 d, 663 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (70 velocities: Gaia RVS, 70): the sets are too coarse for this planet: K < 902.5 m/s, mass < 6.945 M Jup (95%), e held.

![TIC 178172313 b folded, TESS](figures/TIC_178172313_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 178172313 b subtracted; 56,438 points over 2602.27 d, white noise 1362 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 1720. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.74741 d | 427200 | 2.75 | 3229 | 4 | candidate (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 3202692.6; odd/even depths differ by 77.7σ; odd/even depths differ by 71.0σ (419387 and 438034 ppm): an eclipsing binary at 55.4948 d?; secondary eclipse at phase 0.490, 49% of the transit's depth (SNR 1387.9): a companion that bright is a star (eclipsing binary)) |
| 13.89011 d | 298600 | 3.51 | 2957 | 6 | threshold (inconsistent depths: χ²/dof 2389850.0; odd/even depths differ by 2705.1σ; odd/even depths differ by 2558.4σ (117127 and 641343 ppm): an eclipsing binary at 27.7802 d?; secondary eclipse at phase 0.984, 20% of the transit's depth (SNR 693.7): a companion that bright is a star (eclipsing binary)) |
| 26.96386 d | 402800 | 2.58 | 2935 | 4 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 2637399.0; odd/even depths differ by 275.2σ; odd/even depths differ by 150.7σ (421165 and 380807 ppm): an eclipsing binary at 53.9277 d?) |
| 26.35319 d | 572300 | 2.35 | 2603 | 3 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 1586591.7; odd/even depths differ by 813.4σ; odd/even depths differ by 258.8σ (630114 and 3840 ppm): an eclipsing binary at 52.7064 d?) |
| 13.47089 d | 151100 | 5.44 | 2284 | 9 | threshold (inconsistent depths: χ²/dof 1474401.6; odd/even depths differ by 309.7σ; odd/even depths differ by 248.0σ (135768 and 168882 ppm): an eclipsing binary at 26.9418 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

