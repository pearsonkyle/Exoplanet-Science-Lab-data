# HAT-P-33

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239154970 | 6 | 2 min | 93,703 | 2458843 to 2459963 |

## HAT-P-33 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | 39 | 0.808 | 0.10331 +0.00046 −0.00042 | 88.35 +0.82 −0.63 | 0.190 +0.069 −0.094 | 6.63 +0.08 −0.10 | 4.371 +0.013 −0.011 | 10674 +95 −88 | ok, 39 windows |

**All missions on one line:** 39 times over 3.1 yr; T0 2459464.446232 ± 0.000095, P 3.47447540 ± 9.9e-7 d; χ²ᵣ 0.8345, scatter 0.7913 min (median error 0.808 min). No flag.

No period stands out in the O − C.

Period change (not significant): -9.87 ± 171 ms/yr (ΔBIC 3.66).

![O − C of HAT-P-33 b](figures/HAT-P-33_b_oc.svg)

![HAT-P-33 b folded, TESS](figures/HAT-P-33_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-33 b subtracted; 93,407 points over 1120.03 d, white noise 1520 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 13.6. Listed: 64.41848 d (6752 ppm, SNR 40.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.41848 d | 6752 | 2.94 | 40.38 | 2 | threshold (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 17, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 9.4σ (4879 and 7869 ppm): an eclipsing binary at 128.8370 d?; odd/even transits offset by 23.6 min (7.8σ): an eccentric eclipsing binary at 128.8370 d?) |
| 78.22374 d | 4596 | 2.73 | 33.89 | 3 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 287.4; odd/even depths differ by 21.7σ; odd/even depths differ by 21.4σ (144 and 6536 ppm): an eclipsing binary at 156.4475 d?) |
| 57.63854 d | 4332 | 2.96 | 32.99 | 3 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 297.8) |
| 60.84152 d | 4205 | 2.96 | 32.93 | 3 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 298.4) |
| 54.75662 d | 3210 | 2.96 | 28.58 | 4 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 286.9; odd/even depths differ by 15.8σ; odd/even depths differ by 14.8σ (381 and 4229 ppm): an eclipsing binary at 109.5132 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
