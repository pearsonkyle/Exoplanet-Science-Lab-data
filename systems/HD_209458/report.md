# HD 209458

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 420814525 | 2 | 2 min | 35,776 | 2459825 to 2460559 |

## HD 209458 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 15 | 0.12 | 0.12146 +0.00019 −0.00021 | 86.58 +0.05 −0.05 | 0.522 +0.005 −0.005 | 8.75 +0.03 −0.03 | 3.064 +0.003 −0.003 | 14754 +46 −51 | ok, 15 windows |

**All missions on one line:** 15 times over 2.0 yr; T0 2460253.275577 ± 0.000020, P 3.52474920 ± 2.0e-7 d; χ²ᵣ 1.041, scatter 0.1038 min (median error 0.12 min). No flag.

No period stands out in the O − C.

Period change (not significant): 613 ± 839 ms/yr (ΔBIC 2.153).

![O − C of HD 209458 b](figures/HD_209458_b_oc.svg)

![HD 209458 b folded, TESS](figures/HD_209458_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 209458 b subtracted; 35,597 points over 733.949 d, white noise 289 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.053 d | 119.8 | 6.87 | 8.398 | 5 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 55, 3.8σ; another planet's transit or a gap's edge?)) |
| 9.532756 d | 98.73 | 4.65 | 7.067 | 6 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 75, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (216 and 42 ppm): an eclipsing binary at 19.0655 d?) |
| 6.27157 d | 86.98 | 3.72 | 6.453 | 8 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 114, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (33 and 142 ppm): an eclipsing binary at 12.5431 d?) |
| 6.029538 d | 75.17 | 3.99 | 6.082 | 9 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 119, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (129 and 33 ppm): an eclipsing binary at 12.0591 d?) |
| 8.745785 d | 83.24 | 4.52 | 6.048 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)
