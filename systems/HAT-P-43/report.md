# HAT-P-43

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 468987719 | 8 | 2 min | 128,907 | 2458492 to 2460717 |
| K2 | ktwo211317649 | 1 | 59 s | 70,889 | 2458252 to 2458302 |

## HAT-P-43 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | 54 | 2.26 | 0.11541 +0.00101 −0.00095 | 88.83 +0.81 −0.83 | 0.178 +0.118 −0.122 | 8.69 +0.12 −0.24 | 3.238 +0.023 −0.022 | 13319 +235 −219 | ok, 54 windows |
| K2 | 15 | 12 | 1.02 | 0.11428 +0.00081 −0.00072 | 89.18 +0.56 −0.74 | 0.127 +0.111 −0.087 | 8.84 +0.08 −0.16 | 3.197 +0.019 −0.016 | 13059 +186 −165 | ok, 12 windows |

**All missions on one line:** 66 times over 6.7 yr; T0 2458886.805697 ± 0.000143, P 3.33268187 ± 6.0e-7 d; χ²ᵣ 0.9737, scatter 2.143 min (median error 2.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): -47.59 ± 59 ms/yr (ΔBIC 3.54).

![O − C of HAT-P-43 b](figures/HAT-P-43_b_oc.svg)

![HAT-P-43 b folded, TESS](figures/HAT-P-43_b_tess_fold.svg)

![HAT-P-43 b folded, K2](figures/HAT-P-43_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-43 b subtracted; 128,463 points over 2225.33 d, white noise 5595 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.50669 d | 5365 | 1.52 | 7.883 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 42.08587 d | 5163 | 1.52 | 7.595 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 58.91941 d | 5091 | 1.52 | 7.488 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 98.19837 d | 5015 | 1.52 | 7.382 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 16.67986 d | 3343 | 0.432 | 6.514 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HAT-P-43 b subtracted; 70,460 points over 50.8065 d, white noise 893 ppm; periods 0.5 to 25.403 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.03005 d | 2829 | 3.21 | 11.77 | 4 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 2, -5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (3982 and 1694 ppm): an eclipsing binary at 28.0601 d?) |
| 14.33574 d | 2632 | 2.51 | 10.52 | 4 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 3, 3.8σ; another planet's transit or a gap's edge?)) |
| 19.50347 d | 3243 | 1.83 | 10.43 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 1, -5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.4σ (204 and 5031 ppm): an eclipsing binary at 39.0069 d?) |
| 10.11224 d | 2202 | 2.88 | 9.88 | 5 | alias (inconsistent depths: χ²/dof 19.8) |
| 13.00091 d | 2762 | 1.74 | 9.857 | 4 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 27.1) |

![Periodogram, K2](figures/residual_k2.svg)

