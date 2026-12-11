# K2-277

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 404421005 | 3 | 2 min | 42,374 | 2458571 to 2460799 |
| K2 | ktwo212357477 | 1 | 29 min | 3,479 | 2457217 to 2457296 |

## K2-277 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | folded (SNR 11.6) | — | 0.02317 +0.00131 −0.00135 | 86.75 +0.22 −0.22 | 0.835 +0.026 −0.031 | 14.69 +0.62 −0.60 | 1.952 +0.103 −0.098 | 537 +63 −61 | ok, 11 windows |
| K2 | 12 | 12 | 3.13 | 0.02005 +0.00050 −0.00054 | 87.37 +1.16 −0.96 | 0.365 +0.110 −0.155 | 14.86 +0.61 −0.64 | 1.927 +0.046 −0.044 | 402 +20 −21 | ok, 12 windows |

TESS: too shallow to time transit by transit; all 13 transits folded at one period: T0 2459682.33675 ± 0.00168, P 6.3267644 ± 0.0000166 d, 517 ppm in the fold.

**All missions on one line:** 12 times over 0.2 yr; T0 2457259.190937 ± 0.000920, P 6.32657504 ± 2.7e-4 d; χ²ᵣ 2.533, scatter 4.296 min (median error 3.13 min). No flag.

No period stands out in the O − C.

![O − C of K2-277 b](figures/K2-277_b_oc.svg)

![K2-277 b folded, TESS](figures/K2-277_b_tess_fold.svg)

![K2-277 b folded, K2](figures/K2-277_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-277 b subtracted; 42,201 points over 2227.72 d, white noise 874 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 13.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.50239 d | 407.5 | 6.53 | 8.59 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 18.57275 d | 406.7 | 6.51 | 8.563 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 40.59029 d | 916.1 | 1.69 | 8.43 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 36.53126 d | 916.1 | 1.69 | 8.43 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 38.45396 d | 915.3 | 1.69 | 8.422 | 2 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-277 b subtracted; 3,414 points over 78.826 d, white noise 42.99 ppm; periods 0.5 to 39.413 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.58223 d | 183.4 | 4.84 | 8.604 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (282 and 133 ppm): an eclipsing binary at 45.1645 d?) |
| 21.74949 d | 263.1 | 3.41 | 8.463 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 14.36776 d | 215.4 | 1.94 | 8.261 | 4 | residue (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 14.6; odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (441 and 145 ppm): an eclipsing binary at 28.7355 d?) |
| 11.98953 d | 283.1 | 0.867 | 7.941 | 0 |  (0 transits with data) |
| 2.399556 d | 95.66 | 0.705 | 7.106 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

