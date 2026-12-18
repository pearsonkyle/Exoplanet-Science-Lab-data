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

**TESS:** TOI-1338 b subtracted; 608,718 points over 2720.49 d, white noise 2138 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 61.8. Listed: 14.60853 d (58490 ppm, SNR 1611, 67 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.60853 d | 58490 | 4.83 | 1611 | 67 | threshold (inconsistent depths: χ²/dof 1006.4; odd/even depths differ by 19.3σ; odd/even depths differ by 18.9σ (57794 and 59168 ppm): an eclipsing binary at 29.2171 d?; secondary eclipse at phase 0.453, 3407 ppm (SNR 94.9): the planet's dayside, or an eclipsing binary) |
| 29.21724 d | 59620 | 4.75 | 1160 | 33 | alias (inconsistent depths: χ²/dof 470.7; odd/even depths differ by 14.9σ; odd/even depths differ by 12.1σ (60276 and 59034 ppm): an eclipsing binary at 58.4345 d?; secondary eclipse at phase 0.500, 98% of the transit's depth (SNR 1110.3): a companion that bright is a star (eclipsing binary)) |
| 7.304256 d | 28800 | 4.88 | 1133 | 135 | alias (inconsistent depths: χ²/dof 10275.7; odd/even depths differ by 1144.6σ; odd/even depths differ by 1147.6σ (58142 and -11 ppm): an eclipsing binary at 14.6085 d?; secondary eclipse at phase 0.905, 1590 ppm (SNR 63.6): the planet's dayside, or an eclipsing binary) |
| 43.82556 d | 58560 | 4.81 | 961.1 | 24 | alias (inconsistent depths: χ²/dof 1050.1; odd/even depths differ by 22.8σ; odd/even depths differ by 21.7σ (59819 and 57156 ppm): an eclipsing binary at 87.6511 d?; secondary eclipse at phase 0.333, 102% of the transit's depth (SNR 941.5): a companion that bright is a star (eclipsing binary)) |
| 4.869498 d | 18960 | 4.64 | 903.7 | 200 | alias (inconsistent depths: χ²/dof 9149.6; odd/even depths differ by 22.7σ; odd/even depths differ by 22.7σ (18482 and 19435 ppm): an eclipsing binary at 9.7390 d?; secondary eclipse at phase 0.364, 1221 ppm (SNR 55.1): the planet's dayside, or an eclipsing binary) |

![Periodogram, TESS](figures/residual_tess.svg)

