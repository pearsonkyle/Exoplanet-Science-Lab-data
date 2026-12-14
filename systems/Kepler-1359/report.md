# Kepler-1359

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006436029 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1359 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 19 | folded (SNR 16.2) | — | 0.02689 +0.00106 −0.00108 | 89.80 +0.11 −0.09 | 0.314 +0.132 −0.173 | 87.34 +3.27 −3.34 | 5.058 +0.162 −0.157 | 723 +58 −57 | ok, 18 windows |

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455812.90420 ± 0.0042, P 59.4968657 ± 0.000699 d, 757 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1359 b folded, Kepler](figures/Kepler-1359_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1359 b subtracted; 54,801 points over 1238.54 d, white noise 575.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5644636 d | 83.81 | 1.98 | 11.84 | 2004 | threshold (one transit deviates (epoch 1749, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (105 and 62 ppm): an eclipsing binary at 1.1289 d?; secondary eclipse at phase 0.657, 94% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |
| 0.752617 d | 102.1 | 1.6 | 11.2 | 1462 | threshold (inconsistent depths: χ²/dof 1.2; secondary eclipse at phase 0.486, 89% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 1.128929 d | 111.3 | 1.76 | 10.46 | 984 | alias (secondary eclipse at phase 0.335, 77% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 1.317082 d | 127.3 | 1.56 | 10.44 | 836 | threshold (secondary eclipse at phase 0.716, 79% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 0.9407599 d | 93.7 | 1.86 | 9.923 | 1197 | threshold (secondary eclipse at phase 0.399, 87% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

