# TOI-1338 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 260128333 | 42 | 30 min, 2 min | 611,572 | 2458325 to 2461046 |

## TOI-1338 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 10.7) | — | 0.10596 +0.02311 −0.00212 | 89.38 +0.01 −0.09 | 0.887 +0.059 −0.006 | 82.10 +0.56 −6.03 | 5.856 +0.055 −0.048 | 11228 +5430 −446 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 18 transits folded at one period: T0 2459674.35882 ± 0.0116, P 95.1872462 ± 0.0014 d, 1110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no posterior.

![TOI-1338 b folded, TESS](figures/TOI-1338_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1338 b subtracted; 608,818 points over 2720.49 d, white noise 2138 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 61.8. Listed: 14.60862 d (58390 ppm, SNR 1613, 66 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.60862 d | 58390 | 4.83 | 1613 | 66 | threshold (inconsistent depths: χ²/dof 1003.2; odd/even depths differ by 21.3σ; odd/even depths differ by 19.3σ (57712 and 59107 ppm): an eclipsing binary at 29.2172 d?; secondary eclipse at phase 0.453, 3390 ppm (SNR 94.8): the planet's dayside, or an eclipsing binary) |
| 29.21699 d | 59560 | 4.75 | 1164 | 33 | alias (inconsistent depths: χ²/dof 531.0; odd/even depths differ by 14.4σ; odd/even depths differ by 14.4σ (60330 and 58860 ppm): an eclipsing binary at 58.4340 d?; secondary eclipse at phase 0.500, 98% of the transit's depth (SNR 1114.3): a companion that bright is a star (eclipsing binary)) |
| 7.304281 d | 28780 | 4.88 | 1135 | 134 | alias (inconsistent depths: χ²/dof 10381.9; odd/even depths differ by 1146.2σ; odd/even depths differ by 1151.7σ (58186 and -14 ppm): an eclipsing binary at 14.6086 d?; secondary eclipse at phase 0.905, 1601 ppm (SNR 64.2): the planet's dayside, or an eclipsing binary) |
| 43.82591 d | 58510 | 4.81 | 962.3 | 23 | alias (inconsistent depths: χ²/dof 1038.1; odd/even depths differ by 22.1σ; odd/even depths differ by 22.1σ (59693 and 56983 ppm): an eclipsing binary at 87.6518 d?; secondary eclipse at phase 0.333, 102% of the transit's depth (SNR 940.5): a companion that bright is a star (eclipsing binary)) |
| 4.869533 d | 18960 | 4.64 | 906.5 | 200 | alias (inconsistent depths: χ²/dof 9228.7; odd/even depths differ by 22.2σ; odd/even depths differ by 21.8σ (18501 and 19413 ppm): an eclipsing binary at 9.7391 d?; secondary eclipse at phase 0.364, 1227 ppm (SNR 55.6): the planet's dayside, or an eclipsing binary) |

![Periodogram, TESS](figures/residual_tess.svg)
