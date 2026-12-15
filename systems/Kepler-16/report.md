# Kepler-16

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299096355 | 17 | 2 min | 267,115 | 2458683 to 2460584 |
| Kepler | kplr012644769 | 30 | 29 min, 59 s | 935,150 | 2454954 to 2456424 |

## Kepler-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.96) | — | — | — | — | — | — | — | not run |
| Kepler | 4 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-16 b subtracted; 265,795 points over 1900.98 d, white noise 1835 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 276. Listed: 41.07761 d (116100 ppm, SNR 1804, 10 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.07761 d | 116100 | 4.6 | 1804 | 10 | threshold (inconsistent depths: χ²/dof 710.5; odd/even depths differ by 12.1σ; odd/even depths differ by 11.1σ (115113 and 116626 ppm): an eclipsing binary at 82.1552 d?; secondary eclipse at phase 0.489, 20603 ppm (SNR 295.1): the planet's dayside, or an eclipsing binary) |
| 82.15471 d | 116900 | 4.56 | 1476 | 6 | alias (inconsistent depths: χ²/dof 21.5; secondary eclipse at phase 0.500, 99% of the transit's depth (SNR 1027.1): a companion that bright is a star (eclipsing binary)) |
| 20.53886 d | 61490 | 4.49 | 1298 | 18 | alias (inconsistent depths: χ²/dof 90829.2; odd/even depths differ by 1241.3σ; odd/even depths differ by 1239.8σ (139 and 117667 ppm): an eclipsing binary at 41.0777 d?; secondary eclipse at phase 0.979, 9049 ppm (SNR 189.3): the planet's dayside, or an eclipsing binary) |
| 54.76982 d | 52660 | 4.68 | 824.2 | 9 | alias (inconsistent depths: χ²/dof 101254.5; odd/even depths differ by 277.1σ; odd/even depths differ by 277.7σ (32382 and 68196 ppm): an eclipsing binary at 109.5396 d?; secondary eclipse at phase 0.500, 67% of the transit's depth (SNR 463.5): a companion that bright is a star (eclipsing binary)) |
| 71.88135 d | 84250 | 4.71 | 728.5 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 4, -362.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 418.3σ; odd/even depths differ by 276.9σ (112175 and 950 ppm): an eclipsing binary at 143.7627 d?; secondary eclipse at phase 0.429, 43% of the transit's depth (SNR 475.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-16 b subtracted; 931,144 points over 1470.43 d, white noise 324.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 343. Listed: 41.07824 d (116200 ppm, SNR 10770, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.07824 d | 116200 | 4.24 | 10770 | 16 | threshold (inconsistent depths: χ²/dof 991.3; odd/even depths differ by 45.6σ; odd/even depths differ by 96.5σ (115551 and 117638 ppm): an eclipsing binary at 82.1565 d?; secondary eclipse at phase 0.488, 13853 ppm (SNR 1553.0): the planet's dayside, or an eclipsing binary) |
| 82.15369 d | 114600 | 4.35 | 7803 | 8 | alias (inconsistent depths: χ²/dof 480.1; odd/even depths differ by 25.7σ; odd/even depths differ by 165.5σ (117373 and 112334 ppm): an eclipsing binary at 164.3074 d?; secondary eclipse at phase 0.500, 100% of the transit's depth (SNR 7502.7): a companion that bright is a star (eclipsing binary)) |
| 20.53892 d | 47760 | 4.14 | 6818 | 45 | alias (inconsistent depths: χ²/dof 1694899.5; odd/even depths differ by 8635.3σ; odd/even depths differ by 8226.6σ (-3 and 117381 ppm): an eclipsing binary at 41.0778 d?; secondary eclipse at phase 0.978, 6550 ppm (SNR 1025.6): the planet's dayside, or an eclipsing binary) |
| 13.69244 d | 30830 | 4.17 | 5496 | 70 | alias (inconsistent depths: χ²/dof 1336841.6; odd/even depths differ by 135.5σ; odd/even depths differ by 134.5σ (30185 and 31697 ppm): an eclipsing binary at 27.3849 d?; secondary eclipse at phase 0.467, 4013 ppm (SNR 787.7): the planet's dayside, or an eclipsing binary) |
| 61.61672 d | 54830 | 4.48 | 5184 | 16 | alias (inconsistent depths: χ²/dof 2105495.4; odd/even depths differ by 5619.2σ; odd/even depths differ by 5303.7σ (112217 and -44 ppm): an eclipsing binary at 123.2334 d?; secondary eclipse at phase 0.334, 79% of the transit's depth (SNR 3791.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

