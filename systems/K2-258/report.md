# K2-258

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130634730 | 2 | 2 min | 26,499 | 2459553 to 2460799 |
| K2 | ktwo229017395 | 1 | 29 min | 2,404 | 2457583 to 2457652 |

## K2-258 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 12.7 | 0.02483 +0.00057 −0.00054 | 89.80 +0.14 −0.22 | 0.083 +0.087 −0.057 | 23.18 +0.43 −0.43 | 6.402 +0.119 −0.108 | 617 +29 −27 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2457605.401397 ± 0.005170, P 19.08428790 ± 4.0e-3 d; χ²ᵣ 2.89, scatter 28.97 min (median error 12.7 min). No flag.

![O − C of K2-258 b](figures/K2-258_b_oc.svg)

![K2-258 b folded, K2](figures/K2-258_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-258 b subtracted; 26,364 points over 1245.44 d, white noise 5609 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.04375 d | 2637 | 4.58 | 6.67 | 3 | unstable (single event: one transit carries 58% of the SNR²) |
| 12.96871 d | 2637 | 4.58 | 6.592 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 12.70405 d | 2637 | 4.58 | 6.592 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 13.105 d | 2747 | 4.21 | 6.521 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 12.83479 d | 2747 | 4.21 | 6.52 | 2 | alias (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-258 b subtracted; 2,341 points over 69.0389 d, white noise 138.7 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 3.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.9532 d | 567.3 | 1.37 | 8.225 | 2 | residue (one transit deviates (epoch 3, -2.7σ; another planet's transit or a gap's edge?)) |
| 14.92445 d | 784.8 | 0.962 | 7.462 | 0 |  (0 transits with data) |
| 17.94516 d | 183.9 | 5.85 | 7.298 | 4 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 12.5; odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (342 and 39 ppm): an eclipsing binary at 35.8903 d?) |
| 11.99514 d | 192.3 | 5.56 | 7.124 | 4 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 4, 3.4σ; another planet's transit or a gap's edge?)) |
| 1.630945 d | 72.08 | 4.78 | 7.096 | 34 | candidate (one transit deviates (epoch 36, 5.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

