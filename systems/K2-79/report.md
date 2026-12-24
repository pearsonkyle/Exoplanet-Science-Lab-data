# K2-79

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 435339558 | 5 | 2 min | 73,987 | 2459448 to 2460259 |
| K2 | ktwo210402237 | 1 | 29 min | 3,006 | 2457062 to 2457133 |

## K2-79 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | folded (SNR 11.8) | — | 0.03963 +0.00127 −0.00130 | 88.30 +0.39 −0.33 | 0.504 +0.073 −0.103 | 16.82 +0.71 −0.71 | 4.554 +0.154 −0.146 | 1571 +102 −101 | ok, 8 windows |
| K2 | 6 | 6 | 8.53 | 0.02917 +0.00067 −0.00075 | 88.45 +0.38 −0.33 | 0.458 +0.077 −0.098 | 16.89 +0.79 −0.73 | 4.582 +0.086 −0.086 | 851 +39 −43 | ok, 6 windows |

TESS: too shallow to time transit by transit; all 13 transits folded at one period: T0 2459851.98807 ± 0.00323, P 10.9953611 ± 0.000152 d, 923 ppm in the fold.

**All missions on one line:** 6 times over 0.2 yr; T0 2457114.227782 ± 0.003860, P 10.99571233 ± 2.1e-3 d; χ²ᵣ 6.62, scatter 11.45 min (median error 8.53 min). Flags: excess scatter.

![O − C of K2-79 b](figures/K2-79_b_oc.svg)

![K2-79 b folded, TESS](figures/K2-79_b_tess_fold.svg)

![K2-79 b folded, K2](figures/K2-79_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-79 b, TOI-6962.01 subtracted; 73,714 points over 811.679 d, white noise 1989 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 7.03. Listed: 63.81972 d (5405 ppm, SNR 25.81, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.91051 d | 5290 | 3.16 | 25.93 | 2 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 13, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.9σ (6520 and 4785 ppm): an eclipsing binary at 117.8210 d?) |
| 45.04921 d | 5295 | 3.16 | 25.92 | 2 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 17, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.9σ (6520 and 4784 ppm): an eclipsing binary at 90.0984 d?) |
| 63.81972 d | 5405 | 2.9 | 25.81 | 2 | threshold (single event: one transit carries 54% of the SNR²) |
| 47.86362 d | 3684 | 2.25 | 20.61 | 3 | residue (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 1, -11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.9σ; odd/even depths differ by 13.8σ (544 and 5635 ppm): an eclipsing binary at 95.7272 d?) |
| 54.70049 d | 3538 | 2.25 | 20.09 | 3 | residue (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 1, -11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.0σ; odd/even depths differ by 13.8σ (333 and 5371 ppm): an eclipsing binary at 109.4010 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-79 b, TOI-6962.01 subtracted; 2,908 points over 70.5712 d, white noise 92.22 ppm; periods 0.5 to 35.286 d; the periodogram's noise floor is SNR 7.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.22458 d | 3776 | 1.31 | 37.17 | 1 | threshold (1 transit with data) |
| 28.83305 d | 2930 | 1.14 | 28.86 | 1 | threshold (1 transit with data) |
| 22.9147 d | 3374 | 2.06 | 27.22 | 1 | alias (1 transit with data) |
| 8.085272 d | 2320 | 0.565 | 25.52 | 0 | alias (0 transits with data) |
| 13.4827 d | 1726 | 1.24 | 24.88 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
