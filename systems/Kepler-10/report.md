# Kepler-10

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377780790 | 13 | 2 min, 30 min | 179,575 | 2458683 to 2460559 |
| Kepler | kplr011904151 | 35 | 29 min, 59 s | 1,427,735 | 2454954 to 2456424 |

## Kepler-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 342 | folded (SNR 14.7) | — | 0.01324 +0.00078 −0.00077 | 82.67 +2.28 −1.43 | 0.435 +0.083 −0.137 | 3.41 +0.04 −0.04 | 1.754 +0.090 −0.074 | 175 +21 −20 | ok, 148 windows |
| Kepler | 1179 | 1029 | 4.82 | 0.01271 +0.00017 −0.00020 | 83.91 +0.91 −0.66 | 0.362 +0.035 −0.052 | 3.40 +0.04 −0.04 | 1.812 +0.023 −0.017 | 162 +4 −5 | ok, 86 windows |

TESS: too shallow to time transit by transit; all 414 transits folded at one period: T0 2459621.02342 ± 0.00153, P 0.8374910 ± 0.00000237 d, 174 ppm in the fold.

TESS fit: 148 of 295 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: 86 of 1029 windows fitted (one in 12), to keep the fit under 60000 points.

**All missions on one line:** 1029 times over 4.0 yr; T0 2455690.679545 ± 0.000120, P 0.83749103 ± 2.6e-7 d; χ²ᵣ 1.622, scatter 8.283 min (median error 4.82 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -7.86 ± 47.8 ms/yr (ΔBIC 6.892).

![O − C of Kepler-10 b](figures/Kepler-10_b_oc.svg)

![Kepler-10 b folded, TESS](figures/Kepler-10_b_tess_fold.svg)

![Kepler-10 b folded, Kepler](figures/Kepler-10_b_kepler_fold.svg)

## Kepler-10 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 6.61) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | 24 | 2.25 | 0.02059 +0.00010 −0.00012 | 89.49 +0.03 −0.03 | 0.459 +0.020 −0.020 | 48.72 +0.53 −0.56 | 6.880 +0.020 −0.017 | 424 +4 −5 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.61; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 24 times over 3.7 yr; T0 2455696.386550 ± 0.000430, P 45.29431561 ± 4.8e-5 d; χ²ᵣ 1.811, scatter 3.123 min (median error 2.25 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1191 ± 8710 ms/yr (ΔBIC 3.144).

![O − C of Kepler-10 c](figures/Kepler-10_c_oc.svg)

![Kepler-10 c folded, Kepler](figures/Kepler-10_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-10 b, Kepler-10 c subtracted; 178,648 points over 1875.85 d, white noise 1283 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.34921 d | 370 | 6.54 | 7.066 | 4 | alias |
| 83.42402 d | 412.8 | 6.05 | 6.493 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 74.09594 d | 374.6 | 10.8 | 6.419 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 93.44535 d | 497.4 | 4.29 | 6.35 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 72.73624 d | 391.2 | 6.06 | 6.309 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-10 b, Kepler-10 c subtracted; 1,423,580 points over 1470.43 d, white noise 217.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8374877 d | 14.83 | 3.92 | 21.45 | 1180 | residue (inconsistent depths: χ²/dof 2.6) |
| 1.674977 d | 15.09 | 3.97 | 15.46 | 586 | residue (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.510, 84% of the transit's depth (SNR 13.1): a companion that bright is a star (eclipsing binary)) |
| 2.512452 d | 16.48 | 3.95 | 13.77 | 393 | residue (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.338, 84% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |
| 87.47504 d | 66.72 | 5.91 | 12.08 | 11 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 50.5; odd/even depths differ by 7.4σ; odd/even depths differ by 7.4σ (104 and 22 ppm): an eclipsing binary at 174.9501 d?) |
| 3.350001 d | 17.36 | 3.52 | 11.92 | 294 | residue (inconsistent depths: χ²/dof 2.7; secondary eclipse at phase 0.504, 82% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

