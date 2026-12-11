# K2-390

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9030119 | 5 | 30 min, 10 min, 2 min | 45,015 | 2458354 to 2460828 |
| K2 | ktwo245995977 | 1 | 29 min | 3,125 | 2457739 to 2457817 |

## K2-390 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 9.86) | — | 0.03884 +0.00320 −0.00300 | 86.43 +2.07 −1.66 | 0.587 +0.164 −0.332 | 9.26 +0.95 −1.20 | 2.340 +0.340 −0.230 | 1509 +259 −224 | ok, 27 windows |
| K2 | 21 | 17 | 7.17 | 0.04097 +0.00184 −0.00161 | 86.66 +1.48 −1.53 | 0.555 +0.141 −0.210 | 9.55 +1.11 −1.31 | 2.353 +0.070 −0.066 | 1679 +154 −129 | ok, 17 windows |

TESS: too shallow to time transit by transit; all 43 transits folded at one period: T0 2459591.82854 ± 0.00221, P 3.3129488 ± 0.0000103 d, 1560 ppm in the fold.

**All missions on one line:** 17 times over 0.2 yr; T0 2457769.718588 ± 0.000933, P 3.31263884 ± 1.2e-4 d; χ²ᵣ 1.11, scatter 9.284 min (median error 7.17 min). No flag.

No period stands out in the O − C.

![O − C of K2-390 b](figures/K2-390_b_oc.svg)

![K2-390 b folded, TESS](figures/K2-390_b_tess_fold.svg)

![K2-390 b folded, K2](figures/K2-390_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-390 b subtracted; 44,790 points over 2473.99 d, white noise 5370 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 6.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.07047 d | 4856 | 2.62 | 6.954 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 43.62176 d | 4856 | 2.62 | 6.954 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 40.71364 d | 4856 | 2.62 | 6.954 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 26.55193 d | 5110 | 1.46 | 6.755 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 55.11251 d | 3852 | 1.35 | 6.346 | 3 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-390 b subtracted; 3,019 points over 78.1514 d, white noise 268.6 ppm; periods 0.5 to 39.076 d; the periodogram's noise floor is SNR 18.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.97367 d | 29970 | 1.9 | 99.52 | 1 | alias (1 transit with data) |
| 38.11851 d | 26190 | 2.23 | 98.04 | 1 | alias (1 transit with data; odd/even depths differ by 61.8σ (1827 and 30248 ppm): an eclipsing binary at 76.2370 d?) |
| 36.62343 d | 26100 | 7.4 | 90.87 | 1 | threshold (1 transit with data; odd/even depths differ by 40.1σ (956 and 26096 ppm): an eclipsing binary at 73.2469 d?) |
| 25.20256 d | 20300 | 2.72 | 85.77 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -47.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.1σ; odd/even depths differ by 64.4σ (-215 and 28786 ppm): an eclipsing binary at 50.4051 d?) |
| 20.72338 d | 17930 | 2.43 | 81.49 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -51.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.7σ; odd/even depths differ by 71.3σ (40 and 29460 ppm): an eclipsing binary at 41.4468 d?) |

![Periodogram, K2](figures/residual_k2.svg)

