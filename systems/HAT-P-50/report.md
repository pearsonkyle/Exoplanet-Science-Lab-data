# HAT-P-50

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 17746821 | 8 | 2 min | 124,908 | 2458492 to 2460717 |

## HAT-P-50 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 57 | 57 | 2.2 | 0.07806 +0.00042 −0.00050 | 83.07 +0.40 −0.36 | 0.665 +0.020 −0.023 | 5.52 +0.13 −0.12 | 3.708 +0.022 −0.021 | 6093 +66 −78 | ok, 57 windows |

**All missions on one line:** 57 times over 6.1 yr; T0 2459657.676374 ± 0.000221, P 3.12200659 ± 1.1e-6 d; χ²ᵣ 1.165, scatter 5.228 min (median error 2.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 12.7 ± 89.1 ms/yr (ΔBIC 4.019).

![O − C of HAT-P-50 b](figures/HAT-P-50_b_oc.svg)

![HAT-P-50 b folded, TESS](figures/HAT-P-50_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-50 b subtracted; 124,459 points over 2225.36 d, white noise 2128 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.9922 d | 6907 | 1.56 | 23.72 | 2 | threshold (single event: one transit carries 71% of the SNR²) |
| 58.66088 d | 4088 | 1.69 | 19.05 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 18, -10.9σ; another planet's transit or a gap's edge?)) |
| 70.39305 d | 4079 | 1.69 | 19.04 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 15, -10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.5σ; odd/even depths differ by 10.6σ (2324 and 7011 ppm): an eclipsing binary at 140.7861 d?) |
| 40.02554 d | 4922 | 1.29 | 16.75 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 55, -8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.5σ; odd/even depths differ by 11.5σ (1346 and 8128 ppm): an eclipsing binary at 80.0511 d?) |
| 95.71325 d | 4921 | 1.29 | 16.75 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 23, -8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.5σ; odd/even depths differ by 11.5σ (1346 and 8128 ppm): an eclipsing binary at 191.4265 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

