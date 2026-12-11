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

**TESS:** HAT-P-45 b subtracted; 11,708 points over 26.4053 d, white noise 2818 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 3.44. Listed: 8.885937 d (3651 ppm, SNR 7.884, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.885937 d | 3651 | 0.741 | 7.884 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (1930 and 5415 ppm): an eclipsing binary at 17.7719 d?) |
| 3.82484 d | 2095 | 0.738 | 7.066 | 5 | unstable (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 6, 4.8σ; another planet's transit or a gap's edge?)) |
| 2.480201 d | 1518 | 0.818 | 6.8 | 8 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 9, 5.8σ; another planet's transit or a gap's edge?)) |
| 3.1882 d | 1604 | 0.926 | 6.647 | 6 | residue (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 7, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (2377 and 881 ppm): an eclipsing binary at 6.3764 d?) |
| 3.720243 d | 1837 | 0.794 | 6.418 | 5 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 6, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

