# Kepler-320

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275575525 | 9 | 30 min, 10 min, 2 min | 69,566 | 2458683 to 2460533 |
| Kepler | kplr009529744 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-320 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 0.66) | — | — | — | — | — | — | — | not run |
| Kepler | 164 | folded (SNR 14.6) | — | 0.00879 +0.00038 −0.00036 | 88.33 +0.82 −0.53 | 0.420 +0.119 −0.202 | 14.44 +0.59 −0.57 | 4.038 +0.271 −0.206 | 77 +7 −6 | ok, 159 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 174 transits folded at one period: T0 2455690.63802 ± 0.00333, P 8.3714541 ± 0.0000662 d, 74.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-320 b folded, Kepler](figures/Kepler-320_b_kepler_fold.svg)

## Kepler-320 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 77 | folded (SNR 18.1) | — | 0.01094 +0.00033 −0.00032 | 89.30 +0.40 −0.29 | 0.294 +0.112 −0.164 | 24.07 +0.79 −0.93 | 5.500 +0.115 −0.105 | 120 +7 −7 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455688.59225 ± 0.00411, P 17.9343689 ± 0.000175 d, 119 ppm in the fold.

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-320 c folded, Kepler](figures/Kepler-320_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-320 b, Kepler-320 c subtracted; 69,192 points over 1849.77 d, white noise 6438 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27.9. Listed: 2.404566 d (54270 ppm, SNR 340.8, 98 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.404566 d | 54270 | 5.69 | 340.8 | 98 | threshold (inconsistent depths: χ²/dof 67.2; odd/even depths differ by 30.4σ; odd/even depths differ by 30.4σ (49279 and 58959 ppm): an eclipsing binary at 4.8091 d?) |
| 4.809139 d | 59680 | 5.54 | 265.7 | 52 | alias (inconsistent depths: χ²/dof 74.4; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (61073 and 58384 ppm): an eclipsing binary at 9.6183 d?; odd/even transits offset by 3.5 min (4.9σ): an eccentric eclipsing binary at 9.6183 d?; secondary eclipse at phase 0.504, 82% of the transit's depth (SNR 209.7): a companion that bright is a star (eclipsing binary)) |
| 1.202279 d | 27330 | 5.59 | 239.1 | 192 | alias (inconsistent depths: χ²/dof 341.5; odd/even depths differ by 242.4σ; odd/even depths differ by 240.2σ (-448 and 54708 ppm): an eclipsing binary at 2.4046 d?) |
| 7.213734 d | 56740 | 5.51 | 204 | 31 | alias (inconsistent depths: χ²/dof 51.2; odd/even depths differ by 20.4σ; odd/even depths differ by 20.4σ (50366 and 61788 ppm): an eclipsing binary at 14.4275 d?; odd/even transits offset by -4.9 min (4.1σ): an eccentric eclipsing binary at 14.4275 d?; secondary eclipse at phase 0.334, 95% of the transit's depth (SNR 199.1): a companion that bright is a star (eclipsing binary)) |
| 0.8015204 d | 18510 | 5.56 | 195.5 | 290 | alias (inconsistent depths: χ²/dof 288.9; odd/even depths differ by 22.1σ; odd/even depths differ by 22.0σ (20622 and 16450 ppm): an eclipsing binary at 1.6030 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-320 b, Kepler-320 c subtracted; 64,591 points over 1459.45 d, white noise 139.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Listed: 2.404545 d (309.5 ppm, SNR 140.7, 557 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.404545 d | 309.5 | 5.65 | 140.7 | 557 | threshold (inconsistent depths: χ²/dof 33.1; odd/even depths differ by 19.6σ; odd/even depths differ by 19.6σ (354 and 267 ppm): an eclipsing binary at 4.8091 d?) |
| 4.809134 d | 357.8 | 5.54 | 112.2 | 272 | alias (inconsistent depths: χ²/dof 40.3; secondary eclipse at phase 0.504, 73% of the transit's depth (SNR 84.4): a companion that bright is a star (eclipsing binary)) |
| 1.202283 d | 153 | 5.58 | 98.03 | 1122 | alias (inconsistent depths: χ²/dof 25.8; odd/even depths differ by 100.9σ; odd/even depths differ by 100.8σ (-3 and 312 ppm): an eclipsing binary at 2.4046 d?) |
| 7.213586 d | 316.8 | 5.51 | 82.24 | 187 | alias (inconsistent depths: χ²/dof 34.0; odd/even depths differ by 14.2σ; odd/even depths differ by 14.2σ (263 and 373 ppm): an eclipsing binary at 14.4272 d?; secondary eclipse at phase 0.334, 101% of the transit's depth (SNR 81.9): a companion that bright is a star (eclipsing binary)) |
| 9.618208 d | 360.1 | 5.57 | 80.73 | 137 | alias (inconsistent depths: χ²/dof 40.1; secondary eclipse at phase 0.503, 94% of the transit's depth (SNR 74.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

