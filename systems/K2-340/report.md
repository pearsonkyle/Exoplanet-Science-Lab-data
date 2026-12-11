# K2-340

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178246831 | 4 | 2 min | 61,693 | 2459526 to 2460286 |
| K2 | ktwo211923431 | 2 | 29 min | 5,498 | 2457140 to 2458302 |

## K2-340 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.12) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 9.95 | 0.02864 +0.00118 −0.00127 | 89.08 +0.39 −0.28 | 0.578 +0.105 −0.201 | 36.14 +4.32 −3.61 | 5.369 +0.168 −0.160 | 820 +69 −71 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.1 yr; T0 2457381.743340 ± 0.006000, P 29.74118656 ± 4.2e-4 d; χ²ᵣ 4.198, scatter 12.72 min (median error 9.95 min). No flag.

![O − C of K2-340 b](figures/K2-340_b_oc.svg)

![K2-340 b folded, K2](figures/K2-340_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-340 b subtracted; 61,450 points over 759.29 d, white noise 11250 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.68734 d | 6371 | 1.91 | 8.079 | 5 | candidate (inconsistent depths: χ²/dof 10.2) |
| 56.65703 d | 9549 | 1.7 | 7.762 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 20.55463 d | 8865 | 1.01 | 7.187 | 4 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 34, 4.6σ; another planet's transit or a gap's edge?)) |
| 21.83955 d | 10130 | 1.03 | 7.042 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 32, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (4414 and 13940 ppm): an eclipsing binary at 43.6791 d?) |
| 26.54829 d | 6072 | 1.84 | 6.989 | 4 | unstable (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 27, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (8973 and 2689 ppm): an eclipsing binary at 53.0966 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-340 b subtracted; 5,371 points over 1162.34 d, white noise 237.1 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.09011 d | 1459 | 2.92 | 10.01 | 2 | candidate (single event: one transit carries 71% of the SNR²; odd/even depths differ by 3.5σ (946 and 1908 ppm): an eclipsing binary at 92.1802 d?) |
| 44.921 d | 1027 | 4.01 | 8.871 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -3.7σ; another planet's transit or a gap's edge?)) |
| 35.66279 d | 1171 | 2.42 | 8.441 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 22.66234 d | 716.2 | 2.32 | 8.222 | 6 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 14.9; odd/even depths differ by 6.6σ; odd/even depths differ by 5.7σ (1281 and 290 ppm): an eclipsing binary at 45.3247 d?) |
| 31.82765 d | 1004 | 2.54 | 7.606 | 3 | unstable (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 34, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

