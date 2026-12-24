# K2-370

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 456945304 | 5 | 2 min, 3 min | 63,097 | 2459474 to 2461062 |
| K2 | ktwo210797580 | 1 | 29 min | 3,249 | 2457821 to 2457901 |

## K2-370 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 9.7) | — | 0.02359 +0.00115 −0.00129 | 84.70 +0.38 −0.32 | 0.674 +0.038 −0.045 | 7.31 +0.11 −0.11 | 1.732 +0.086 −0.067 | 556 +55 −59 | ok, 45 windows |
| K2 | 33 | 25 | 6.21 | 0.02602 +0.00046 −0.00043 | 84.44 +0.25 −0.25 | 0.706 +0.025 −0.023 | 7.29 +0.12 −0.11 | 1.678 +0.046 −0.046 | 677 +24 −22 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2460266.98715 ± 0.00176, P 2.1408049 ± 0.00000822 d, 467 ppm in the fold.

**All missions on one line:** 25 times over 0.2 yr; T0 2457856.435709 ± 0.000923, P 2.14072998 ± 9.6e-5 d; χ²ᵣ 2.315, scatter 11.88 min (median error 6.21 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-370 b](figures/K2-370_b_oc.svg)

![K2-370 b folded, TESS](figures/K2-370_b_tess_fold.svg)

![K2-370 b folded, K2](figures/K2-370_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-370 b subtracted; 62,841 points over 1587.7 d, white noise 1319 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 13.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.23685 d | 14440 | 1.38 | 49.69 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, -28.0σ; another planet's transit or a gap's edge?)) |
| 59.29556 d | 14440 | 1.38 | 49.69 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -28.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.4σ; odd/even depths differ by 36.5σ (1784 and 23315 ppm): an eclipsing binary at 118.5911 d?) |
| 55.06016 d | 14440 | 1.38 | 49.69 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -28.0σ; another planet's transit or a gap's edge?)) |
| 51.38948 d | 14440 | 1.38 | 49.69 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, -28.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.4σ; odd/even depths differ by 36.5σ (1784 and 23315 ppm): an eclipsing binary at 102.7790 d?) |
| 48.17764 d | 14440 | 1.38 | 49.69 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, -28.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-370 b subtracted; 3,115 points over 80.1128 d, white noise 80.98 ppm; periods 0.5 to 40.056 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.01771 d | 1952 | 4.68 | 10.49 | 2 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (1017 and 2790 ppm): an eclipsing binary at 80.0354 d?) |
| 27.32334 d | 1734 | 4.89 | 10.15 | 3 | residue (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 1, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.7σ (2762 and 1198 ppm): an eclipsing binary at 54.6467 d?; odd/even transits offset by -122.3 min (5.0σ): an eccentric eclipsing binary at 54.6467 d?) |
| 18.18579 d | 1562 | 4.64 | 9.585 | 3 | residue (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.8σ (2047 and 776 ppm): an eclipsing binary at 36.3716 d?) |
| 27.99522 d | 1540 | 4.93 | 9.486 | 3 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (2758 and 745 ppm): an eclipsing binary at 55.9904 d?) |
| 21.76815 d | 3105 | 2.18 | 9.271 | 1 |  (1 transit with data; odd/even depths differ by 6.2σ (3244 and 374 ppm): an eclipsing binary at 43.5363 d?) |

![Periodogram, K2](figures/residual_k2.svg)
