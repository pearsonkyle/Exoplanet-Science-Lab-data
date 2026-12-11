# K2-86

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 25958378 | 4 | 2 min | 59,672 | 2459448 to 2460259 |
| K2 | ktwo210718708 | 1 | 29 min | 3,021 | 2457062 to 2457133 |

## K2-86 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 5.45) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 7 | 5.64 | 0.02648 +0.00102 −0.00092 | 88.94 +0.66 −0.61 | 0.413 +0.171 −0.246 | 22.35 +1.84 −2.26 | 2.804 +0.099 −0.094 | 701 +55 −48 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.45; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2457096.343378 ± 0.001800, P 8.77713085 ± 1.0e-3 d; χ²ᵣ 1.497, scatter 29.31 min (median error 5.64 min). No flag.

![O − C of K2-86 b](figures/K2-86_b_oc.svg)

![K2-86 b folded, K2](figures/K2-86_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-86 b subtracted; 59,445 points over 811.655 d, white noise 3855 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.52708 d | 2259 | 1.59 | 7.882 | 5 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 12.7; odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (3127 and 1051 ppm): an eclipsing binary at 31.0542 d?) |
| 17.90736 d | 1936 | 1.91 | 7.605 | 5 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 44, 4.8σ; another planet's transit or a gap's edge?)) |
| 10.34651 d | 1346 | 1.92 | 7.097 | 9 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 8.6) |
| 8.946805 d | 1334 | 1.83 | 6.836 | 9 | residue (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 89, 5.1σ; another planet's transit or a gap's edge?)) |
| 0.9401817 d | 377.1 | 1.96 | 6.311 | 91 | candidate (one transit deviates (epoch 854, 6.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-86 b subtracted; 2,927 points over 70.4281 d, white noise 166.8 ppm; periods 0.5 to 35.214 d; the periodogram's noise floor is SNR 4.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.37967 d | 1138 | 0.934 | 9.85 | 0 | unstable (0 transits with data) |
| 33.58268 d | 546.7 | 5.39 | 9.604 | 2 | candidate (single event: one transit carries 76% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (737 and 385 ppm): an eclipsing binary at 67.1654 d?) |
| 4.689349 d | 1137 | 0.357 | 9.323 | 0 |  (0 transits with data) |
| 19.75608 d | 403.4 | 5.38 | 8.594 | 4 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 10.9157 d | 286.5 | 4.64 | 8.184 | 7 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 9.8; odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (42 and 439 ppm): an eclipsing binary at 21.8314 d?) |

![Periodogram, K2](figures/residual_k2.svg)

