# Kepler-274

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137892978 | 1 | 2 min | 18,404 | 2460313 to 2460340 |
| Kepler | kplr003348082 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-274 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 113 | folded (SNR 14.9) | — | 0.01469 +0.00051 −0.00049 | 89.22 +0.50 −0.61 | 0.221 +0.157 −0.140 | 16.12 +0.56 −0.60 | 5.422 +0.142 −0.161 | 216 +15 −14 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455694.86218 ± 0.00481, P 11.6348928 ± 0.000133 d, 206 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-274 b folded, Kepler](figures/Kepler-274_b_kepler_fold.svg)

## Kepler-274 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.26) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 10.8) | — | 0.01816 +0.00101 −0.00091 | 88.55 +0.11 −0.11 | 0.827 +0.023 −0.031 | 32.63 +1.65 −1.51 | 4.613 +0.195 −0.180 | 330 +38 −32 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455705.45689 ± 0.0044, P 33.1982144 ± 0.000347 d, 269 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-274 c folded, Kepler](figures/Kepler-274_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-274 b, Kepler-274 c subtracted; 18,318 points over 26.665 d, white noise 31750 ppm; periods 0.5 to 13.333 d; the periodogram's noise floor is SNR 3.43. Listed: 3.978819 d (19240 ppm, SNR 10.43, 6 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.978819 d | 19240 | 3.29 | 10.43 | 6 | candidate (odd/even transits offset by -47.4 min (3.1σ): an eccentric eclipsing binary at 7.9576 d?) |
| 7.964042 d | 23930 | 2.74 | 8.824 | 3 | alias |
| 1.988992 d | 9514 | 3.49 | 8.144 | 13 | alias (inconsistent depths: χ²/dof 3.9; odd/even depths differ by 6.0σ; odd/even depths differ by 5.8σ (18561 and 4832 ppm): an eclipsing binary at 3.9780 d?) |
| 6.550812 d | 20710 | 2.59 | 7.473 | 4 | candidate (single event: one transit carries 67% of the SNR²) |
| 1.321372 d | 6609 | 3.58 | 6.911 | 20 | alias (inconsistent depths: χ²/dof 3.6) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-274 b, Kepler-274 c subtracted; 64,609 points over 1459.45 d, white noise 450.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Listed: 3.982169 d (325.6 ppm, SNR 26.09, 338 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.982169 d | 325.6 | 2.19 | 26.09 | 338 | threshold (inconsistent depths: χ²/dof 4.2; odd/even depths differ by 3.0σ; odd/even transits offset by 51.7 min (16.2σ): an eccentric eclipsing binary at 7.9643 d?) |
| 7.964357 d | 430.8 | 1.76 | 21.69 | 166 | alias (inconsistent depths: χ²/dof 5.5; secondary eclipse at phase 0.505, 77% of the transit's depth (SNR 16.9): a companion that bright is a star (eclipsing binary)) |
| 1.991104 d | 169.8 | 1.89 | 17.79 | 668 | alias (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 18.2σ; odd/even depths differ by 18.0σ (341 and -4 ppm): an eclipsing binary at 3.9822 d?) |
| 15.92882 d | 478.7 | 1.74 | 16.7 | 82 | alias (inconsistent depths: χ²/dof 6.1; secondary eclipse at phase 0.500, 82% of the transit's depth (SNR 14.0): a companion that bright is a star (eclipsing binary)) |
| 11.94649 d | 347.4 | 2.01 | 15.59 | 115 | alias (inconsistent depths: χ²/dof 4.7; odd/even transits offset by 50.5 min (9.4σ): an eccentric eclipsing binary at 23.8930 d?; secondary eclipse at phase 0.333, 95% of the transit's depth (SNR 14.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
