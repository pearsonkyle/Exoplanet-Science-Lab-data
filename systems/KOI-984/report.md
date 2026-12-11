# KOI-984

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122784501 | 7 | 2 min, 10 min | 105,406 | 2458683 to 2460533 |
| Kepler | kplr001161345 | 34 | 29 min, 59 s | 1,077,375 | 2454954 to 2456424 |

## KOI-984 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 302 | 250 | 3.11 | 0.03441 +0.00026 −0.00038 | 86.62 +0.11 −0.17 | 0.863 +0.012 −0.010 | 13.12 +0.32 −0.47 | 1.607 +0.005 −0.013 | 1184 +18 −26 | ok, not converged, 125 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (3 passes).

Kepler fit: 125 of 250 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 250 times over 3.9 yr; T0 2455630.994640 ± 0.002260, P 4.28756982 ± 2.8e-5 d; χ²ᵣ 364.4, scatter 64.28 min (median error 3.11 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 498.54 d, half-amplitude 58.01 ± 0.231 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.24e-62.

![O − C of KOI-984 b](figures/KOI-984_b_oc.svg)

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
| 72.9314 d | 406 | 12.2 | 20.67 | 18 | residue (inconsistent depths: χ²/dof 80.4; odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (512 and 318 ppm): an eclipsing binary at 145.8628 d?; odd/even transits offset by -86.8 min (3.7σ): an eccentric eclipsing binary at 145.8628 d?; secondary eclipse at phase 0.118, 79% of the transit's depth (SNR 17.0): a companion that bright is a star (eclipsing binary)) |
| 98.61 d | 616 | 7.63 | 20.59 | 13 | residue (inconsistent depths: χ²/dof 29.9; secondary eclipse at phase 0.347, 65% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 81.46157 d | 485.4 | 7.5 | 19.35 | 17 | residue (inconsistent depths: χ²/dof 77.7; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (596 and 374 ppm): an eclipsing binary at 162.9231 d?; secondary eclipse at phase 0.047, 84% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 64.29722 d | 395.6 | 9.09 | 19.06 | 21 | residue (inconsistent depths: χ²/dof 55.7; odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (263 and 533 ppm): an eclipsing binary at 128.5944 d?; secondary eclipse at phase 0.074, 78% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 8.4835 d | 124.2 | 11.9 | 17.97 | 159 | residue (inconsistent depths: χ²/dof 27.4; secondary eclipse at phase 0.576, 48% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

