# K2-31

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 50171060 | 1 | 2 min | 12,250 | 2460775 to 2460799 |
| K2 | ktwo204129699 | 1 | 29 min | 2,408 | 2456894 to 2456970 |

## K2-31 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 0.731 | 0.13125 +0.06550 −0.02412 | 79.81 +0.94 −1.38 | 0.984 +0.082 −0.042 | 5.56 +0.30 −0.21 | 0.981 +0.021 −0.018 | 17226 +21483 −5749 | ok, 14 windows |
| K2 | 27 | 27 | 0.369 | 0.12150 +0.04257 −0.01588 | 80.31 +0.64 −1.11 | 0.961 +0.058 −0.030 | 5.71 +0.21 −0.26 | 0.994 +0.017 −0.018 | 14763 +12156 −3607 | ok, 27 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 41 times over 10.7 yr; T0 2457197.998719 ± 0.000050, P 1.25785051 ± 6.2e-8 d; χ²ᵣ 1.773, scatter 0.9262 min (median error 0.42 min). No flag.

No period stands out in the O − C.

Period change (not significant): -28.41 ± 98.9 ms/yr (ΔBIC 3.567).

![O − C of K2-31 b](figures/K2-31_b_oc.svg)

![K2-31 b folded, TESS](figures/K2-31_b_tess_fold.svg)

![K2-31 b folded, K2](figures/K2-31_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-31 b subtracted; 12,180 points over 23.6722 d, white noise 1057 ppm; periods 0.5 to 11.603 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8384022 d | 665.5 | 0.161 | 5.248 | 20 | residue |
| 1.821958 d | 175.4 | 3.52 | 4.71 | 10 | alias |
| 0.6308457 d | 381.2 | 0.268 | 4.483 | 27 | alias |
| 1.176216 d | 174 | 2.37 | 4.441 | 14 | residue |
| 1.278615 d | 467.7 | 0.338 | 4.438 | 14 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-31 b subtracted; 2,264 points over 64.0331 d, white noise 91.65 ppm; periods 0.5 to 32.017 d; the periodogram's noise floor is SNR 4.3. Listed: 17.22007 d (326.3 ppm, SNR 13.13, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.22007 d | 326.3 | 6.29 | 13.13 | 4 | candidate (inconsistent depths: χ²/dof 12.7; odd/even transits offset by -95.7 min (3.2σ): an eccentric eclipsing binary at 34.4401 d?) |
| 8.619731 d | 164.7 | 8.25 | 11.01 | 7 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 17.4; odd/even depths differ by 7.8σ; odd/even depths differ by 7.8σ (49 and 281 ppm): an eclipsing binary at 17.2395 d?) |
| 23.64564 d | 507.6 | 3.91 | 10.89 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 6.89888 d | 787.1 | 0.29 | 10.39 | 0 |  (0 transits with data) |
| 14.01574 d | 1190 | 0.859 | 10.28 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

