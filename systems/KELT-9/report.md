# KELT-9

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 16740101 | 6 | 2 min | 101,837 | 2458683 to 2460559 |

## KELT-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 100 | 99 | 0.378 | 0.08099 +0.00015 −0.00014 | 83.51 +0.41 −0.43 | 0.349 +0.020 −0.020 | 3.08 +0.02 −0.02 | 3.852 +0.005 −0.005 | 6559 +25 −23 | ok, 50 windows |

TESS fit: 50 of 99 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 99 times over 5.1 yr; T0 2459690.605925 ± 0.000038, P 1.48111899 ± 8.3e-8 d; χ²ᵣ 1.961, scatter 0.6572 min (median error 0.378 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 4.7062 d, half-amplitude 0.5317 ± 0.0551 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.87e-11.

![O − C of KELT-9 b](figures/KELT-9_b_oc.svg)

![KELT-9 b folded, TESS](figures/KELT-9_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-9 b subtracted; 101,433 points over 1875.85 d, white noise 338.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.48112 d | 338.8 | 3.59 | 19.68 | 98 | residue |
| 0.7405634 d | 193.3 | 3.7 | 15.97 | 198 | residue (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 11.6σ; odd/even depths differ by 10.8σ (333 and 71 ppm): an eclipsing binary at 1.4811 d?) |
| 2.962251 d | 340.5 | 3.48 | 13.92 | 49 | residue (secondary eclipse at phase 0.497, 91% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 4.443356 d | 365.1 | 3.53 | 12.31 | 33 | residue (secondary eclipse at phase 0.668, 87% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 0.9874169 d | 156.3 | 3.68 | 11.04 | 146 | residue (secondary eclipse at phase 0.492, 92% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

