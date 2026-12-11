# K2-30

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26017005 | 5 | 2 min | 74,377 | 2459448 to 2460259 |
| K2 | ktwo210957318 | 1 | 29 min | 3,068 | 2457062 to 2457133 |

## K2-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | 27 | 2.1 | 0.12781 +0.00162 −0.00175 | 86.74 +0.25 −0.24 | 0.687 +0.029 −0.034 | 12.08 +0.37 −0.37 | 2.323 +0.029 −0.030 | 16334 +417 −445 | ok, 27 windows |
| K2 | 15 | 15 | 0.429 | 0.13027 +0.00081 −0.00105 | 86.25 +0.14 −0.13 | 0.735 +0.014 −0.016 | 11.23 +0.20 −0.18 | 2.401 +0.012 −0.014 | 16970 +213 −272 | ok, 15 windows |

**All missions on one line:** 42 times over 8.7 yr; T0 2457240.041721 ± 0.000082, P 4.09847579 ± 5.5e-7 d; χ²ᵣ 1.691, scatter 1.96 min (median error 1.88 min). No flag.

No period stands out in the O − C.

Period change (not significant): -20.99 ± 90.4 ms/yr (ΔBIC 3.646).

![O − C of K2-30 b](figures/K2-30_b_oc.svg)

![K2-30 b folded, TESS](figures/K2-30_b_tess_fold.svg)

![K2-30 b folded, K2](figures/K2-30_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-30 b subtracted; 74,103 points over 811.681 d, white noise 5692 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.01214 d | 4464 | 2.85 | 9.827 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (6152 and 2207 ppm): an eclipsing binary at 90.0243 d?) |
| 55.94279 d | 6017 | 1.59 | 9.609 | 2 | candidate (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (7574 and 3565 ppm): an eclipsing binary at 111.8856 d?) |
| 66.11421 d | 6015 | 1.59 | 9.608 | 2 | alias (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (7574 and 3565 ppm): an eclipsing binary at 132.2284 d?) |
| 72.72629 d | 5881 | 1.7 | 9.583 | 2 | untested (single event: one transit carries 88% of the SNR²) |
| 60.60524 d | 5881 | 1.7 | 9.583 | 2 | candidate (single event: one transit carries 88% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-30 b subtracted; 2,988 points over 70.7755 d, white noise 200.9 ppm; periods 0.5 to 35.388 d; the periodogram's noise floor is SNR 14.4. Listed: 26.28343 d (4810 ppm, SNR 49.58, 3 transits); 27.13556 d (3643 ppm, SNR 46.65, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.98528 d | 5718 | 1.37 | 58.77 | 3 | residue (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 2, -31.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.1σ) |
| 22.68666 d | 10600 | 1.72 | 52.35 | 1 | residue (1 transit with data) |
| 15.62731 d | 8690 | 1.55 | 49.82 | 1 | alias (1 transit with data) |
| 26.28343 d | 4810 | 2.31 | 49.58 | 3 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 556.2; odd/even depths differ by 6.8σ; odd/even depths differ by 6.9σ (5597 and 4243 ppm): an eclipsing binary at 52.5669 d?) |
| 23.44366 d | 8559 | 1.73 | 48.49 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

