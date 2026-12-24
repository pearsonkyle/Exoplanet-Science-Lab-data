# K2-239

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 374339566 | 3 | 2 min | 45,440 | 2459527 to 2460286 |
| K2 | ktwo248545986 | 1 | 29 min | 3,473 | 2457906 to 2457985 |

## K2-239 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| K2 | 12 | 10 | 6.88 | 0.03003 +0.00138 −0.00140 | 88.49 +0.16 −0.14 | 0.688 +0.055 −0.066 | 26.03 +0.75 −0.72 | 1.181 +0.072 −0.075 | 902 +85 −82 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 0.2 yr; T0 2457950.105372 ± 0.002230, P 5.23891498 ± 5.8e-4 d; χ²ᵣ 3.472, scatter 25.92 min (median error 6.88 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-239 b](figures/K2-239_b_oc.svg)

![K2-239 b folded, K2](figures/K2-239_b_k2_fold.svg)

## K2-239 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| K2 | 10 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-239 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 5.36) | — | — | — | — | — | — | — | not run |
| K2 | 8 | not recovered (fold SNR 1.61) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.36; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.61; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-239 b, K2-239 c, K2-239 d subtracted; 45,282 points over 758.841 d, white noise 4629 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.02034 d | 5721 | 1.29 | 10.16 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.7σ (3918 and 8104 ppm): an eclipsing binary at 54.0407 d?) |
| 26.05533 d | 5717 | 1.29 | 10.16 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 2.5σ; another planet's transit or a gap's edge?)) |
| 33.16133 d | 4631 | 1.29 | 9.539 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.2σ (2154 and 5765 ppm): an eclipsing binary at 66.3227 d?) |
| 26.61145 d | 4492 | 1.96 | 9.347 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 36.28341 d | 4721 | 1.19 | 9.305 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-239 b, K2-239 c, K2-239 d subtracted; 3,389 points over 79.5821 d, white noise 189 ppm; periods 0.5 to 39.791 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7767128 d | 94.12 | 0.81 | 4.775 | 0 |  (0 transits with data) |
| 0.5309968 d | 61.82 | 1.13 | 4.559 | 39 | alias (one transit deviates (epoch 34, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ (15 and 116 ppm): an eclipsing binary at 1.0620 d?) |
| 0.8582949 d | 103.1 | 0.747 | 4.48 | 0 |  (0 transits with data) |
| 0.6130905 d | 72.92 | 0.881 | 4.416 | 0 |  (0 transits with data) |
| 0.6331357 d | 59.15 | 1.3 | 4.176 | 55 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 9.5) |

![Periodogram, K2](figures/residual_k2.svg)
