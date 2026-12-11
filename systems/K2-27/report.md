# K2-27

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363548415 | 3 | 2 min | 47,335 | 2459527 to 2460285 |
| K2 | ktwo201546283 | 1 | 29 min | 3,446 | 2456810 to 2456890 |

## K2-27 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 10.3) | — | 0.04444 +0.00247 −0.00275 | 88.71 +0.73 −0.52 | 0.377 +0.131 −0.210 | 16.55 +0.70 −0.66 | 3.027 +0.162 −0.149 | 1975 +225 −237 | ok, 10 windows |
| K2 | 12 | 12 | 1.83 | 0.04965 +0.00078 −0.00084 | 88.26 +0.32 −0.30 | 0.503 +0.061 −0.076 | 16.56 +0.70 −0.69 | 2.883 +0.036 −0.034 | 2466 +78 −83 | ok, 12 windows |

TESS: too shallow to time transit by transit; all 12 transits folded at one period: T0 2459907.39154 ± 0.00283, P 6.7721712 ± 0.0000874 d, 2440 ppm in the fold.

**All missions on one line:** 12 times over 0.2 yr; T0 2456839.929761 ± 0.000428, P 6.77144451 ± 1.3e-4 d; χ²ᵣ 1.726, scatter 2.833 min (median error 1.83 min). No flag.

No period stands out in the O − C.

![O − C of K2-27 b](figures/K2-27_b_oc.svg)

![K2-27 b folded, TESS](figures/K2-27_b_tess_fold.svg)

![K2-27 b folded, K2](figures/K2-27_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-27 b subtracted; 47,178 points over 758.923 d, white noise 4587 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.42412 d | 5491 | 7.19 | 13.55 | 3 | alias (single event: one transit carries 55% of the SNR²; odd/even depths differ by 3.8σ (5730 and 3229 ppm): an eclipsing binary at 52.8482 d?) |
| 38.93944 d | 6050 | 6.06 | 11.54 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 39.4385 d | 4542 | 3.67 | 10.52 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 39.93475 d | 4991 | 2.41 | 9.702 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 6.615395 d | 1896 | 2.68 | 8.389 | 9 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 8.6; odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (444 and 3190 ppm): an eclipsing binary at 13.2308 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-27 b subtracted; 3,396 points over 79.9292 d, white noise 150.3 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.20745 d | 605.3 | 2.36 | 11.78 | 3 | residue (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 2, -4.0σ; another planet's transit or a gap's edge?)) |
| 29.17033 d | 854.9 | 1.51 | 11.75 | 2 | residue (single event: one transit carries 81% of the SNR²) |
| 25.74908 d | 597.4 | 1.86 | 10.1 | 2 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.4σ (276 and 767 ppm): an eclipsing binary at 51.4982 d?) |
| 24.79651 d | 547.2 | 1.99 | 9.774 | 3 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |
| 17.90986 d | 612 | 2.03 | 9.731 | 2 | residue (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 3, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.3σ (270 and 785 ppm): an eclipsing binary at 35.8197 d?) |

![Periodogram, K2](figures/residual_k2.svg)

