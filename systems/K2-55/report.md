# K2-55

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437704321 | 3 | 10 min, 2 min | 28,719 | 2459062 to 2460828 |
| K2 | ktwo205924614 | 1 | 29 min | 2,979 | 2456978 to 2457046 |

## K2-55 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | folded (SNR 22.3) | — | 0.05712 +0.00170 −0.00176 | 87.79 +1.11 −0.84 | 0.416 +0.120 −0.195 | 10.79 +0.72 −0.75 | 1.967 +0.041 −0.037 | 3263 +197 −198 | ok, 19 windows |
| K2 | 22 | 21 | 2.02 | 0.05665 +0.00143 −0.00124 | 88.22 +1.06 −1.02 | 0.321 +0.153 −0.186 | 10.61 +0.45 −0.64 | 2.006 +0.033 −0.030 | 3210 +164 −139 | ok, 21 windows |

TESS: too shallow to time transit by transit; all 26 transits folded at one period: T0 2459943.82651 ± 0.00165, P 2.8492816 ± 0.00000924 d, 3350 ppm in the fold.

**All missions on one line:** 21 times over 0.2 yr; T0 2457014.764918 ± 0.000284, P 2.84922903 ± 3.9e-5 d; χ²ᵣ 0.8501, scatter 4.468 min (median error 2.02 min). No flag.

No period stands out in the O − C.

![O − C of K2-55 b](figures/K2-55_b_oc.svg)

![K2-55 b folded, TESS](figures/K2-55_b_tess_fold.svg)

![K2-55 b folded, K2](figures/K2-55_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-55 b subtracted; 28,595 points over 1766.57 d, white noise 4005 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 12.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.69462 d | 9583 | 1.67 | 19.55 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.1σ (15359 and 2460 ppm): an eclipsing binary at 65.3892 d?) |
| 33.97676 d | 9583 | 1.67 | 19.55 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.1σ (15359 and 2460 ppm): an eclipsing binary at 67.9535 d?) |
| 35.36357 d | 9583 | 1.67 | 19.55 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.1σ (15359 and 2460 ppm): an eclipsing binary at 70.7271 d?) |
| 36.8684 d | 9583 | 1.67 | 19.55 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.1σ (15358 and 2459 ppm): an eclipsing binary at 73.7368 d?) |
| 40.29802 d | 9582 | 1.67 | 19.55 | 2 | untested (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.3σ; odd/even depths differ by 13.1σ (15359 and 2460 ppm): an eclipsing binary at 80.5960 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-55 b subtracted; 2,891 points over 68.3645 d, white noise 202.8 ppm; periods 0.5 to 34.182 d; the periodogram's noise floor is SNR 5.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.01874 d | 2762 | 1.22 | 19.36 | 1 | threshold (1 transit with data) |
| 22.59172 d | 3095 | 2.91 | 18.09 | 1 | threshold (1 transit with data) |
| 9.318788 d | 6497 | 0.647 | 16.46 | 0 | alias (0 transits with data) |
| 14.22179 d | 308100 | 0.745 | 16.35 | 0 | alias (0 transits with data) |
| 18.05096 d | 1465 | 2.98 | 14.65 | 3 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 2, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.9σ; odd/even depths differ by 15.9σ (163 and 3508 ppm): an eclipsing binary at 36.1019 d?) |

![Periodogram, K2](figures/residual_k2.svg)

