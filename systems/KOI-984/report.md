# KOI-984

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122784501 | 7 | 2 min, 10 min | 105,406 | 2458683 to 2460533 |
| Kepler | kplr001161345 | 34 | 29 min, 59 s | 1,077,375 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 7.966 d in 3 of 6 sectors; 5-95 % range 20.57 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 63.69 mmag (an upper bound). Rotation period: **7.966 d** (TESS).

## KOI-984 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 302 | 250 | 3.11 | 0.03437 +0.00044 −0.00040 | 86.58 +0.13 −0.13 | 0.866 +0.009 −0.010 | 13.01 +0.37 −0.34 | 1.605 +0.015 −0.014 | 1182 +30 −27 | ok, 125 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (3 passes).

Kepler fit: 125 of 250 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 250 times over 3.9 yr; T0 2455630.994640 ± 0.002260, P 4.28756982 ± 2.8e-5 d; χ²ᵣ 364.4, scatter 64.28 min (median error 3.11 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 498.54 d, half-amplitude 58.01 ± 0.231 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.24e-62.

![O − C of KOI-984 b](figures/KOI-984_b_oc.svg)

**Velocities:** no velocities.

![KOI-984 b folded, Kepler](figures/KOI-984_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-984 b subtracted; 104,921 points over 1849.78 d, white noise 3786 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.52085 d | 348400 | 0.232 | 187.6 | 1 | residue (1 transit with data) |
| 85.81533 d | 346500 | 0.232 | 183.8 | 1 | residue (1 transit with data) |
| 98.09323 d | 336300 | 0.232 | 183.5 | 1 | residue (1 transit with data) |
| 84.03377 d | 324000 | 0.232 | 183.4 | 1 | residue (1 transit with data) |
| 71.31432 d | 323900 | 0.325 | 181.4 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-984 b subtracted; 1,059,843 points over 1470.33 d, white noise 325.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.92874 d | 438.2 | 10.3 | 20.62 | 18 | residue (inconsistent depths: χ²/dof 79.7; odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (540 and 347 ppm): an eclipsing binary at 145.8575 d?; secondary eclipse at phase 0.117, 76% of the transit's depth (SNR 16.1): a companion that bright is a star (eclipsing binary)) |
| 98.61 d | 616 | 7.63 | 20.59 | 13 | residue (inconsistent depths: χ²/dof 29.9; secondary eclipse at phase 0.347, 65% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 81.46157 d | 485.4 | 7.5 | 19.35 | 17 | residue (inconsistent depths: χ²/dof 77.7; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (596 and 374 ppm): an eclipsing binary at 162.9231 d?; secondary eclipse at phase 0.047, 84% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 64.29722 d | 395.6 | 9.09 | 19.06 | 21 | residue (inconsistent depths: χ²/dof 55.7; odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (263 and 533 ppm): an eclipsing binary at 128.5944 d?; secondary eclipse at phase 0.074, 78% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 8.482468 d | 153.3 | 5.28 | 16.98 | 155 | residue (inconsistent depths: χ²/dof 20.9; secondary eclipse at phase 0.567, 44% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-984 b subtracted; 1,160,072 points over 5579.5 d, white noise 333.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.92363 d | 435.9 | 10.3 | 22.67 | 22 | residue (inconsistent depths: χ²/dof 80.4; odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (522 and 355 ppm): an eclipsing binary at 145.8473 d?; secondary eclipse at phase 0.117, 76% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |
| 98.61087 d | 597.6 | 8.14 | 22.46 | 15 | residue (inconsistent depths: χ²/dof 30.9; secondary eclipse at phase 0.348, 71% of the transit's depth (SNR 16.1): a companion that bright is a star (eclipsing binary)) |
| 81.45962 d | 439.3 | 10 | 21.88 | 18 | residue (inconsistent depths: χ²/dof 87.2; odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (536 and 341 ppm): an eclipsing binary at 162.9192 d?; secondary eclipse at phase 0.047, 81% of the transit's depth (SNR 16.0): a companion that bright is a star (eclipsing binary)) |
| 64.30102 d | 394.3 | 9.09 | 20.99 | 23 | residue (inconsistent depths: χ²/dof 63.8; odd/even depths differ by 7.8σ; odd/even depths differ by 7.7σ (253 and 542 ppm): an eclipsing binary at 128.6020 d?; secondary eclipse at phase 0.076, 74% of the transit's depth (SNR 14.8): a companion that bright is a star (eclipsing binary)) |
| 68.00897 d | 356.8 | 10.6 | 19.1 | 22 | residue (inconsistent depths: χ²/dof 64.1; secondary eclipse at phase 0.873, 65% of the transit's depth (SNR 13.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

