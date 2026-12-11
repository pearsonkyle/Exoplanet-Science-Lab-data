# K2-119

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293460551 | 3 | 2 min | 47,869 | 2459500 to 2459579 |
| K2 | ktwo211770795 | 2 | 29 min | 5,585 | 2457140 to 2458302 |

## K2-119 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| K2 | 17 | 15 | 8.1 | 0.03255 +0.00098 −0.00105 | 88.77 +0.19 −0.16 | 0.472 +0.059 −0.074 | 21.20 +0.34 −0.37 | 2.667 +0.091 −0.082 | 1060 +65 −67 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 15 times over 3.2 yr; T0 2457635.748416 ± 0.001430, P 7.72891432 ± 2.0e-5 d; χ²ᵣ 1.091, scatter 9.762 min (median error 8.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10700 ± 31000 ms/yr (ΔBIC 2.578).

![O − C of K2-119 b](figures/K2-119_b_oc.svg)

![K2-119 b folded, K2](figures/K2-119_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-119 b subtracted; 47,738 points over 78.2999 d, white noise 13080 ppm; periods 0.5 to 39.15 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.40945 d | 5504 | 5.03 | 7.754 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.0σ (7547 and 1333 ppm): an eclipsing binary at 42.8189 d?) |
| 25.62375 d | 10320 | 1.23 | 7.484 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?)) |
| 17.57046 d | 6140 | 2 | 7.266 | 5 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 4, 4.5σ; another planet's transit or a gap's edge?)) |
| 18.00026 d | 8064 | 1.19 | 6.653 | 4 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.1σ (12080 and 4608 ppm): an eclipsing binary at 36.0005 d?) |
| 10.71322 d | 3504 | 4.15 | 6.497 | 6 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 6, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (1401 and 5859 ppm): an eclipsing binary at 21.4264 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-119 b subtracted; 5,483 points over 1162.71 d, white noise 278.1 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 5.68. Listed: 48.17392 d (1152 ppm, SNR 14.74, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.47046 d | 2153 | 1.95 | 17.64 | 2 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 26, 2.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ (168 and 2176 ppm): an eclipsing binary at 88.9409 d?) |
| 70.23462 d | 2094 | 5.37 | 16.84 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 46.2516 d | 2467 | 2.13 | 16.66 | 1 |  (1 transit with data; odd/even depths differ by 3.8σ (1772 and 2712 ppm): an eclipsing binary at 92.5032 d?; odd/even transits offset by 63.6 min (12.4σ): an eccentric eclipsing binary at 92.5032 d?) |
| 52.55473 d | 1344 | 3.24 | 14.94 | 3 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 1, -8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 9.1σ (189 and 1935 ppm): an eclipsing binary at 105.1095 d?) |
| 48.17392 d | 1152 | 4.17 | 14.74 | 3 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 49.1; odd/even depths differ by 9.3σ; odd/even depths differ by 9.7σ (165 and 1710 ppm): an eclipsing binary at 96.3478 d?) |

![Periodogram, K2](figures/residual_k2.svg)

