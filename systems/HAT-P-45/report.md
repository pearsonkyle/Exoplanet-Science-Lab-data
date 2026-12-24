# HAT-P-45

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 167227214 | 1 | 2 min | 11,801 | 2460480 to 2460506 |

## HAT-P-45 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 1.2 | 0.10921 +0.00124 −0.00115 | 88.69 +0.88 −1.21 | 0.166 +0.144 −0.112 | 7.50 +0.11 −0.24 | 3.411 +0.030 −0.028 | 11928 +272 −250 | ok, 5 windows |

**All missions on one line:** 5 times over 0.1 yr; T0 2460495.445738 ± 0.000370, P 3.12909116 ± 1.8e-4 d; χ²ᵣ 0.1385, scatter 0.3225 min (median error 1.2 min). No flag.

![O − C of HAT-P-45 b](figures/HAT-P-45_b_oc.svg)

![HAT-P-45 b folded, TESS](figures/HAT-P-45_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-45 b subtracted; 11,714 points over 26.4081 d, white noise 2818 ppm; periods 0.5 to 10.314 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.874233 d | 2996 | 1.06 | 7.671 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.0σ (1533 and 4726 ppm): an eclipsing binary at 17.7485 d?) |
| 3.825055 d | 2118 | 0.739 | 7.141 | 5 | unstable (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 6, 4.9σ; another planet's transit or a gap's edge?)) |
| 2.480279 d | 1507 | 0.818 | 6.756 | 8 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 9, 5.8σ; another planet's transit or a gap's edge?)) |
| 3.720209 d | 1840 | 0.794 | 6.439 | 5 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 6, 5.4σ; another planet's transit or a gap's edge?)) |
| 1.912482 d | 1430 | 0.638 | 6.042 | 9 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 12, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (470 and 2248 ppm): an eclipsing binary at 3.8250 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
