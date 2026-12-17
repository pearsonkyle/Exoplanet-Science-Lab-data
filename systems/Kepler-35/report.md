# Kepler-35

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271040768 | 10 | 2 min | 177,850 | 2458683 to 2460559 |
| Kepler | kplr009837578 | 25 | 29 min, 59 s | 577,869 | 2454965 to 2456424 |

## Kepler-35 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | not recovered (fold SNR 1.42) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.42; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-35 b subtracted; 177,187 points over 1875.85 d, white noise 52540 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 31.7. Listed: 10.36687 d (209300 ppm, SNR 201.6, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.36687 d | 209300 | 5.91 | 201.6 | 25 | threshold (inconsistent depths: χ²/dof 87.9; odd/even depths differ by 42.7σ; odd/even depths differ by 40.2σ (293288 and 209598 ppm): an eclipsing binary at 20.7337 d?; odd/even transits offset by -156.6 min (137.2σ): an eccentric eclipsing binary at 20.7337 d?) |
| 20.73369 d | 371900 | 4.2 | 193 | 11 | alias (inconsistent depths: χ²/dof 10.8; secondary eclipse at phase 0.505, 67% of the transit's depth (SNR 143.8): a companion that bright is a star (eclipsing binary)) |
| 41.46721 d | 379000 | 4.05 | 156.4 | 7 | alias (one transit deviates (epoch 0, -6.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.753, 68% of the transit's depth (SNR 111.3): a companion that bright is a star (eclipsing binary)) |
| 5.183372 d | 100000 | 6.1 | 141.2 | 50 | alias (inconsistent depths: χ²/dof 466.0; odd/even depths differ by 145.7σ; odd/even depths differ by 144.6σ (1271 and 206360 ppm): an eclipsing binary at 10.3667 d?) |
| 31.10042 d | 203900 | 6.15 | 131.1 | 10 | alias (inconsistent depths: χ²/dof 44.2; odd/even depths differ by 17.6σ; odd/even depths differ by 26.6σ (287770 and 204020 ppm): an eclipsing binary at 62.2008 d?; odd/even transits offset by -157.6 min (78.0σ): an eccentric eclipsing binary at 62.2008 d?; secondary eclipse at phase 0.334, 96% of the transit's depth (SNR 112.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-35 b subtracted; 575,751 points over 1459.46 d, white noise 549.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 158. Listed: 10.36646 d (158700 ppm, SNR 9068, 124 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.36646 d | 158700 | 6.52 | 9068 | 124 | threshold (inconsistent depths: χ²/dof 153675.2; odd/even depths differ by 2287.3σ; odd/even depths differ by 886.5σ (195954 and 161547 ppm): an eclipsing binary at 20.7329 d?) |
| 20.73364 d | 211800 | 5.8 | 8850 | 62 | alias (inconsistent depths: χ²/dof 3233.4; odd/even depths differ by 59.8σ; odd/even depths differ by 59.4σ (213221 and 210377 ppm): an eclipsing binary at 41.4673 d?; secondary eclipse at phase 0.495, 83% of the transit's depth (SNR 5131.5): a companion that bright is a star (eclipsing binary)) |
| 41.46704 d | 214700 | 5.72 | 6432 | 33 | alias (inconsistent depths: χ²/dof 2251.2; odd/even depths differ by 57.1σ; odd/even depths differ by 52.7σ (212952 and 216479 ppm): an eclipsing binary at 82.9341 d?; secondary eclipse at phase 0.501, 96% of the transit's depth (SNR 5871.7): a companion that bright is a star (eclipsing binary)) |
| 5.183284 d | 70180 | 6.61 | 6059 | 250 | alias (inconsistent depths: χ²/dof 257620.3; odd/even depths differ by 6792.3σ; odd/even depths differ by 6815.2σ (-20 and 159240 ppm): an eclipsing binary at 10.3666 d?) |
| 31.09998 d | 165300 | 6.65 | 5563 | 43 | alias (inconsistent depths: χ²/dof 128005.8; odd/even depths differ by 610.8σ; odd/even depths differ by 251.9σ (197059 and 181554 ppm): an eclipsing binary at 62.2000 d?; secondary eclipse at phase 0.334, 94% of the transit's depth (SNR 5139.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

