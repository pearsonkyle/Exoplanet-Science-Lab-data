# HAT-P-46

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 104866616 | 1 | 2 min | 11,722 | 2460480 to 2460506 |

## HAT-P-46 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 1.42 | 0.08682 +0.00228 −0.00247 | 86.17 +1.69 −1.29 | 0.547 +0.119 −0.201 | 9.34 +1.14 −0.94 | 3.051 +0.093 −0.073 | 7538 +401 −423 | ok, 3 windows |

**All missions on one line:** 3 times over 0.0 yr; T0 2460490.282371 ± 0.000803, P 4.46210700 ± 4.6e-4 d; χ²ᵣ 2.009, scatter 1.162 min (median error 1.42 min). No flag.

![O − C of HAT-P-46 b](figures/HAT-P-46_b_oc.svg)

![HAT-P-46 b folded, TESS](figures/HAT-P-46_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-46 b subtracted; 11,630 points over 26.4051 d, white noise 1934 ppm; periods 0.5 to 10.312 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.838628 d | 1134 | 2.13 | 7.845 | 4 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?)) |
| 3.94157 d | 1130 | 1.59 | 7.014 | 4 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (1884 and 397 ppm): an eclipsing binary at 7.8831 d?) |
| 2.681308 d | 714.5 | 2.99 | 6.985 | 6 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (1301 and 288 ppm): an eclipsing binary at 5.3626 d?) |
| 3.506935 d | 776.7 | 2.36 | 6.668 | 5 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.0σ (1660 and 227 ppm): an eclipsing binary at 7.0139 d?) |
| 3.214876 d | 623 | 3.44 | 6.295 | 6 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (904 and 197 ppm): an eclipsing binary at 6.4298 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

