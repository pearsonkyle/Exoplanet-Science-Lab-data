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

**TESS:** K2-70 b subtracted; 25,485 points over 1380.8 d, white noise 6001 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 16.5. Listed: 20.80688 d (38340 ppm, SNR 42.34, 2 transits); 21.13041 d (43150 ppm, SNR 42, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.80688 d | 38340 | 2.27 | 42.34 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 25.7σ (71529 and 20386 ppm): an eclipsing binary at 41.6138 d?) |
| 21.13041 d | 43150 | 1.67 | 42 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.0σ; odd/even depths differ by 24.6σ (70255 and 19134 ppm): an eclipsing binary at 42.2608 d?) |
| 19.79311 d | 39670 | 1.29 | 35.98 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.8σ; odd/even depths differ by 29.9σ (71149 and 4674 ppm): an eclipsing binary at 39.5862 d?) |
| 10.40275 d | 22200 | 1.9 | 32.7 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 540.0; odd/even depths differ by 26.9σ; odd/even depths differ by 27.5σ (2795 and 40872 ppm): an eclipsing binary at 20.8055 d?) |
| 10.56643 d | 23520 | 1.62 | 31.97 | 3 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 625.2; odd/even depths differ by 26.8σ; odd/even depths differ by 27.2σ (2667 and 43187 ppm): an eclipsing binary at 21.1329 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-70 b subtracted; 3,070 points over 69.0798 d, white noise 94.56 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 4.61. Listed: 31.04937 d (265 ppm, SNR 10.29, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.98102 d | 1051 | 1.76 | 16.48 | 1 |  (1 transit with data) |
| 0.6742918 d | 111000 | 0.32 | 13.84 | 0 | threshold (0 transits with data) |
| 0.5721301 d | 22530000000 | 0.365 | 13.68 | 0 | threshold (0 transits with data) |
| 0.7764326 d | 25750000000 | 0.399 | 13.68 | 0 | threshold (0 transits with data) |
| 0.919457 d | 23950000000 | 0.422 | 13.68 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

