# K2-182

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366631954 | 7 | 30 min, 2 min, 3 min | 82,533 | 2458492 to 2461063 |
| K2 | ktwo211359660 | 2 | 29 min | 5,365 | 2457140 to 2458302 |

## K2-182 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | folded (SNR 20.4) | — | 0.03181 +0.00083 −0.00087 | 89.10 +0.55 −0.56 | 0.225 +0.126 −0.137 | 14.14 +0.38 −0.43 | 2.564 +0.053 −0.044 | 1012 +53 −54 | ok, 28 windows |
| K2 | 27 | 25 | 3.53 | 0.03086 +0.00063 −0.00061 | 88.87 +0.61 −0.45 | 0.288 +0.100 −0.152 | 14.24 +0.40 −0.49 | 2.573 +0.042 −0.041 | 952 +39 −37 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 37 transits folded at one period: T0 2459779.69857 ± 0.00223, P 4.7369696 ± 0.0000142 d, 1010 ppm in the fold.

**All missions on one line:** 25 times over 3.2 yr; T0 2457539.109624 ± 0.000878, P 4.73696376 ± 8.1e-6 d; χ²ᵣ 4.08, scatter 12.18 min (median error 3.53 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -4732 ± 13500 ms/yr (ΔBIC 2.72).

![O − C of K2-182 b](figures/K2-182_b_oc.svg)

![K2-182 b folded, TESS](figures/K2-182_b_tess_fold.svg)

![K2-182 b folded, K2](figures/K2-182_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-182 b subtracted; 82,241 points over 2571.28 d, white noise 1962 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 56.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.41911 d | 9996 | 3.56 | 65.08 | 2 | untested (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 30, 39.2σ; another planet's transit or a gap's edge?)) |
| 63.31433 d | 9996 | 3.56 | 65.08 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 40, 39.2σ; another planet's transit or a gap's edge?)) |
| 69.07018 d | 9985 | 3.56 | 65.04 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 15, -39.2σ; another planet's transit or a gap's edge?)) |
| 81.15105 d | 11130 | 2.77 | 62.43 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, -40.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.1σ; odd/even depths differ by 57.0σ (21274 and 760 ppm): an eclipsing binary at 162.3021 d?) |
| 73.42162 d | 11190 | 2.77 | 62.35 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -40.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.9σ; odd/even depths differ by 56.9σ (761 and 21274 ppm): an eclipsing binary at 146.8432 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-182 b subtracted; 5,192 points over 1162.2 d, white noise 102.7 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.94516 d | 1978 | 2.32 | 19.13 | 1 |  (1 transit with data; odd/even depths differ by 6.1σ (960 and 2148 ppm): an eclipsing binary at 149.8903 d?) |
| 70.26122 d | 2082 | 2.11 | 19.13 | 1 |  (1 transit with data) |
| 31.09281 d | 1929 | 1.28 | 18.45 | 1 | alias (1 transit with data; odd/even depths differ by 9.8σ (463 and 2355 ppm): an eclipsing binary at 62.1856 d?) |
| 26.96458 d | 1656 | 1.35 | 17.37 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 42, -7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ) |
| 25.75598 d | 1600 | 1.33 | 16.81 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

