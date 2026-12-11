# K2-334

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 330687113 | 5 | 2 min, 3 min | 63,433 | 2459500 to 2461063 |
| K2 | ktwo211730024 | 1 | 29 min | 3,495 | 2458095 to 2458175 |

## K2-334 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 19.3) | — | 0.03804 +0.00114 −0.00108 | 84.94 +0.36 −0.37 | 0.824 +0.020 −0.024 | 9.34 +0.42 −0.42 | 2.653 +0.066 −0.062 | 1447 +88 −81 | ok, 18 windows |
| K2 | 16 | 16 | 1.82 | 0.03796 +0.00046 −0.00039 | 84.88 +0.32 −0.31 | 0.830 +0.017 −0.018 | 9.29 +0.40 −0.36 | 2.636 +0.035 −0.036 | 1441 +35 −30 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2460280.42715 ± 0.00219, P 5.1138428 ± 0.0000248 d, 1170 ppm in the fold.

**All missions on one line:** 16 times over 0.2 yr; T0 2458137.722501 ± 0.000303, P 5.11379208 ± 6.2e-5 d; χ²ᵣ 0.9186, scatter 2.004 min (median error 1.82 min). No flag.

No period stands out in the O − C.

![O − C of K2-334 b](figures/K2-334_b_oc.svg)

![K2-334 b folded, TESS](figures/K2-334_b_tess_fold.svg)

![K2-334 b folded, K2](figures/K2-334_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-334 b subtracted; 63,195 points over 1562.58 d, white noise 1816 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.60939 d | 525.6 | 4.13 | 6.277 | 5 | alias |
| 7.885932 d | 291.3 | 4.86 | 6.108 | 13 | candidate |
| 2.426049 d | 149.6 | 5.54 | 5.602 | 38 | candidate |
| 3.032858 d | 198.3 | 3.84 | 5.35 | 28 | candidate |
| 14.67342 d | 470.1 | 4.33 | 5.159 | 4 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-334 b subtracted; 3,425 points over 79.4736 d, white noise 76.15 ppm; periods 0.5 to 39.737 d; the periodogram's noise floor is SNR 3.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.54349 d | 855.5 | 2.97 | 14.34 | 1 |  (1 transit with data) |
| 34.98823 d | 514.5 | 3.68 | 14.16 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.2σ (279 and 715 ppm): an eclipsing binary at 69.9765 d?) |
| 36.36027 d | 879.9 | 2.39 | 14.06 | 1 |  (1 transit with data; odd/even depths differ by 8.2σ (857 and 91 ppm): an eclipsing binary at 72.7205 d?) |
| 20.24267 d | 439.4 | 1.96 | 12.9 | 4 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 59.6; odd/even depths differ by 13.4σ; odd/even depths differ by 12.6σ (934 and 46 ppm): an eclipsing binary at 40.4853 d?) |
| 13.49443 d | 455.3 | 1.34 | 12.25 | 3 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 5, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ) |

![Periodogram, K2](figures/residual_k2.svg)

