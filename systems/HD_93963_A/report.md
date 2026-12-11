# HD 93963 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 368435330 | 2 | 2 min | 31,678 | 2458900 to 2459636 |

## HD 93963 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 9.24) | — | 0.01275 +0.00068 −0.00070 | 86.68 +2.02 −1.94 | 0.251 +0.140 −0.153 | 4.31 +0.08 −0.08 | 1.821 +0.049 −0.071 | 163 +18 −17 | ok, 44 windows |

TESS: too shallow to time transit by transit; all 52 transits folded at one period: T0 2459268.09453 ± 0.00193, P 1.0391420 ± 0.00000946 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 93963 A b folded, TESS](figures/HD_93963_A_b_tess_fold.svg)

## HD 93963 A c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | 13 | 2.82 | 0.02806 +0.00042 −0.00043 | 86.58 +0.20 −0.20 | 0.593 +0.025 −0.027 | 9.95 +0.19 −0.17 | 2.353 +0.036 −0.028 | 787 +24 −24 | ok, 13 windows |

**All missions on one line:** 13 times over 2.0 yr; T0 2459387.677668 ± 0.000569, P 3.64514049 ± 6.2e-6 d; χ²ᵣ 1.287, scatter 3.543 min (median error 2.82 min). No flag.

No period stands out in the O − C.

Period change (not significant): -37620 ± 24400 ms/yr (ΔBIC -0.4894).

![O − C of HD 93963 A c](figures/HD_93963_A_c_oc.svg)

![HD 93963 A c folded, TESS](figures/HD_93963_A_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 93963 A b, HD 93963 A c, TOI-1797.02 subtracted; 31,567 points over 735.846 d, white noise 526.9 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.047527 d | 233.6 | 2.03 | 7.761 | 12 | unstable (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 6.6) |
| 8.093922 d | 356.9 | 1.56 | 7.72 | 6 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 89, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (739 and 157 ppm): an eclipsing binary at 16.1878 d?) |
| 10.16445 d | 432.1 | 1.38 | 7.281 | 4 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 71, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (988 and 231 ppm): an eclipsing binary at 20.3289 d?) |
| 11.58817 d | 454.4 | 1.22 | 7.182 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 62, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (256 and 641 ppm): an eclipsing binary at 23.1763 d?) |
| 2.02377 d | 148.2 | 1.98 | 6.628 | 22 | alias (inconsistent depths: χ²/dof 4.9; odd/even depths differ by 4.3σ; odd/even depths differ by 4.1σ (54 and 237 ppm): an eclipsing binary at 4.0475 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

