# K2-121

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 7059054 | 5 | 2 min | 76,771 | 2459500 to 2460286 |

## K2-121 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 1.78 | 0.10322 +0.00215 −0.00277 | 88.06 +0.81 −0.54 | 0.422 +0.090 −0.163 | 15.82 +0.85 −0.73 | 2.063 +0.028 −0.027 | 10655 +449 −563 | ok, 20 windows |

**All missions on one line:** 20 times over 2.1 yr; T0 2459809.038730 ± 0.000270, P 5.18575675 ± 4.0e-6 d; χ²ᵣ 0.8169, scatter 1.532 min (median error 1.78 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4809 ± 6000 ms/yr (ΔBIC 2.353).

![O − C of K2-121 b](figures/K2-121_b_oc.svg)

![K2-121 b folded, TESS](figures/K2-121_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-121 b subtracted; 76,499 points over 785.113 d, white noise 3787 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.22285 d | 3298 | 4.11 | 10.87 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 68.02982 d | 3445 | 3.78 | 9.823 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 55.75804 d | 3189 | 3.21 | 9.547 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 43.64772 d | 2256 | 4.11 | 9.411 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 1, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (1569 and 3414 ppm): an eclipsing binary at 87.2954 d?) |
| 34.1079 d | 3182 | 2.63 | 8.55 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (1740 and 4394 ppm): an eclipsing binary at 68.2158 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

