# HAT-P-39

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14770122 | 5 | 2 min | 74,430 | 2459500 to 2460286 |

## HAT-P-39 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | 30 | 1.92 | 0.10153 +0.00070 −0.00077 | 85.01 +0.56 −0.49 | 0.539 +0.037 −0.046 | 6.20 +0.18 −0.17 | 4.226 +0.034 −0.030 | 10308 +142 −156 | ok, 30 windows |

**All missions on one line:** 30 times over 2.1 yr; T0 2459801.611478 ± 0.000252, P 3.54387143 ± 2.6e-6 d; χ²ᵣ 1.074, scatter 1.935 min (median error 1.92 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3713 ± 3740 ms/yr (ΔBIC 2.344).

![O − C of HAT-P-39 b](figures/HAT-P-39_b_oc.svg)

![HAT-P-39 b folded, TESS](figures/HAT-P-39_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-39 b subtracted; 74,158 points over 785.297 d, white noise 3032 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.72305 d | 2142 | 1.44 | 8.245 | 5 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 33, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.8σ (4196 and 1045 ppm): an eclipsing binary at 43.4461 d?) |
| 20.57053 d | 1291 | 1.8 | 6.797 | 7 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 35, 6.1σ; another planet's transit or a gap's edge?)) |
| 30.6582 d | 1959 | 1.71 | 6.62 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 23, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.8σ (2809 and 418 ppm): an eclipsing binary at 61.3164 d?) |
| 10.86359 d | 1314 | 1.35 | 6.607 | 9 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 67, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (1910 and 648 ppm): an eclipsing binary at 21.7272 d?) |
| 13.4598 d | 1240 | 1.57 | 6.122 | 7 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 54, 6.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

