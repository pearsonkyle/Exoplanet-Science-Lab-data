# K2-331

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 46296576 | 4 | 2 min, 3 min | 49,925 | 2459500 to 2461063 |
| K2 | ktwo211502222 | 1 | 29 min | 3,456 | 2458096 to 2458175 |

## K2-331 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 7 | 9.22 | 0.01582 +0.00065 −0.00061 | 88.95 +0.49 −0.36 | 0.336 +0.106 −0.154 | 18.40 +0.44 −0.50 | 3.753 +0.135 −0.131 | 250 +21 −19 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2458119.736234 ± 0.025100, P 9.44100118 ± 1.7e-2 d; χ²ᵣ 144.7, scatter 142.6 min (median error 9.22 min). Flags: excess scatter.

![O − C of K2-331 b](figures/K2-331_b_oc.svg)

![K2-331 b folded, K2](figures/K2-331_b_k2_fold.svg)

## K2-331 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.46) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 3.69 | 0.02369 +0.00052 −0.00063 | 88.98 +0.09 −0.08 | 0.592 +0.038 −0.042 | 33.18 +0.90 −0.79 | 4.418 +0.107 −0.109 | 561 +25 −29 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2458136.298671 ± 0.002710, P 22.99262011 ± 2.9e-3 d; χ²ᵣ 2.743, scatter 6.606 min (median error 3.69 min). No flag.

![O − C of K2-331 c](figures/K2-331_c_oc.svg)

![K2-331 c folded, K2](figures/K2-331_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-331 b, K2-331 c subtracted; 49,744 points over 1562.58 d, white noise 1467 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 67.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.65462 d | 9622 | 3.12 | 75.81 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 34, 50.9σ; another planet's transit or a gap's edge?)) |
| 42.17381 d | 9622 | 3.12 | 75.81 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 36, 50.9σ; another planet's transit or a gap's edge?)) |
| 41.03398 d | 9625 | 3.12 | 75.8 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 37, 51.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 70.7σ; odd/even depths differ by 73.9σ (20492 and 1032 ppm): an eclipsing binary at 82.0680 d?) |
| 43.37877 d | 9625 | 3.12 | 75.8 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 35, 51.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 70.7σ; odd/even depths differ by 73.9σ (20494 and 1032 ppm): an eclipsing binary at 86.7575 d?) |
| 46.00779 d | 9626 | 3.12 | 75.8 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 33, 51.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 70.7σ; odd/even depths differ by 73.9σ (20496 and 1032 ppm): an eclipsing binary at 92.0156 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-331 b, K2-331 c subtracted; 3,358 points over 79.4531 d, white noise 64.24 ppm; periods 0.5 to 39.727 d; the periodogram's noise floor is SNR 9.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.85054 d | 2465 | 3.19 | 46.72 | 1 | residue (1 transit with data; odd/even depths differ by 23.2σ (2446 and 118 ppm): an eclipsing binary at 77.7011 d?) |
| 36.38132 d | 2670 | 3.09 | 46.5 | 1 | residue (1 transit with data) |
| 37.57087 d | 2695 | 2.26 | 45.37 | 1 | residue (1 transit with data; odd/even depths differ by 28.2σ (2713 and 80 ppm): an eclipsing binary at 75.1417 d?) |
| 31.17182 d | 2979 | 1.59 | 42.01 | 1 | residue (1 transit with data) |
| 26.51098 d | 2966 | 1.64 | 41.85 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

