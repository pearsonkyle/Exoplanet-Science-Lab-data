# K2-70

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 250979498 | 2 | 2 min | 25,606 | 2459448 to 2460829 |
| K2 | ktwo206181769 | 1 | 29 min | 3,119 | 2456977 to 2457046 |

## K2-70 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.47) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 3.57 | 0.03097 +0.00120 −0.00116 | 88.82 +0.70 −0.60 | 0.553 +0.160 −0.287 | 27.05 +3.97 −4.22 | 3.448 +0.093 −0.094 | 959 +76 −71 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.47; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457012.402878 ± 0.002300, P 13.97980406 ± 1.9e-3 d; χ²ᵣ 4.533, scatter 5.914 min (median error 3.57 min). No flag.

![O − C of K2-70 b](figures/K2-70_b_oc.svg)

![K2-70 b folded, K2](figures/K2-70_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-70 b subtracted; 25,489 points over 1380.8 d, white noise 6001 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 16.2. Listed: 20.80688 d (38350 ppm, SNR 41.2, 2 transits); 21.13041 d (43170 ppm, SNR 40.82, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.80688 d | 38350 | 2.27 | 41.2 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.3σ; odd/even depths differ by 25.0σ (71534 and 20391 ppm): an eclipsing binary at 41.6138 d?) |
| 21.13041 d | 43170 | 1.67 | 40.82 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.4σ; odd/even depths differ by 23.9σ (70260 and 19139 ppm): an eclipsing binary at 42.2608 d?) |
| 19.79311 d | 39690 | 1.29 | 35.33 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -21.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.3σ; odd/even depths differ by 29.4σ (71154 and 4679 ppm): an eclipsing binary at 39.5862 d?) |
| 10.40274 d | 22230 | 1.91 | 31.66 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 505.5; odd/even depths differ by 26.0σ; odd/even depths differ by 26.6σ (2797 and 40863 ppm): an eclipsing binary at 20.8055 d?) |
| 10.56646 d | 23080 | 1.7 | 31.02 | 3 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 592.0; odd/even depths differ by 26.2σ; odd/even depths differ by 26.3σ (2717 and 41998 ppm): an eclipsing binary at 21.1329 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-70 b subtracted; 3,070 points over 69.0798 d, white noise 94.68 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.6. Listed: 31.04937 d (265.3 ppm, SNR 10.29, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.259451 d | 465.2 | 0.74 | 10.49 | 0 |  (0 transits with data) |
| 31.04937 d | 265.3 | 6.16 | 10.29 | 3 | candidate (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 22.6) |
| 7.673615 d | 157.9 | 5.78 | 10.04 | 9 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 17.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 6.2σ (61 and 261 ppm): an eclipsing binary at 15.3472 d?) |
| 8.603734 d | 435.2 | 0.692 | 9.464 | 0 |  (0 transits with data) |
| 5.865113 d | 318.2 | 0.717 | 8.696 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
