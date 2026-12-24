# K2-348

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 117275513 | 6 | 30 min, 2 min, 3 min | 65,051 | 2458870 to 2461063 |
| K2 | ktwo212204403 | 1 | 29 min | 3,351 | 2458096 to 2458175 |

## K2-348 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | folded (SNR 16.2) | — | 0.03435 +0.00124 −0.00126 | 88.85 +0.67 −0.50 | 0.261 +0.110 −0.150 | 13.07 +0.30 −0.29 | 2.734 +0.065 −0.062 | 1180 +87 −85 | ok, 26 windows |
| K2 | 14 | 14 | 3.82 | 0.03549 +0.00071 −0.00067 | 89.08 +0.58 −0.51 | 0.210 +0.113 −0.130 | 13.06 +0.26 −0.27 | 2.773 +0.051 −0.051 | 1259 +51 −47 | ok, 14 windows |

TESS: too shallow to time transit by transit; all 32 transits folded at one period: T0 2459967.47766 ± 0.00227, P 4.6886227 ± 0.0000168 d, 1250 ppm in the fold.

**All missions on one line:** 14 times over 0.2 yr; T0 2458134.222866 ± 0.000919, P 4.68841615 ± 1.8e-4 d; χ²ᵣ 2.035, scatter 8.344 min (median error 3.82 min). No flag.

No period stands out in the O − C.

![O − C of K2-348 b](figures/K2-348_b_oc.svg)

![K2-348 b folded, TESS](figures/K2-348_b_tess_fold.svg)

![K2-348 b folded, K2](figures/K2-348_b_k2_fold.svg)

## K2-348 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 6.13) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 6 | 6.53 | 0.03079 +0.00077 −0.00065 | 89.57 +0.27 −0.30 | 0.188 +0.124 −0.117 | 25.14 +0.53 −0.54 | 3.845 +0.078 −0.090 | 948 +48 −40 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.13; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2458129.533472 ± 0.001920, P 12.54780542 ± 1.1e-3 d; χ²ᵣ 1.544, scatter 6.855 min (median error 6.53 min). No flag.

![O − C of K2-348 c](figures/K2-348_c_oc.svg)

![K2-348 c folded, K2](figures/K2-348_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-348 b, K2-348 c subtracted; 64,802 points over 2192.47 d, white noise 2848 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.54326 d | 1644 | 1.8 | 6.194 | 3 | candidate |
| 5.040799 d | 590.2 | 1.31 | 5.428 | 24 | alias |
| 16.36599 d | 824.2 | 1.95 | 5.361 | 9 | candidate |
| 6.248683 d | 436.6 | 3.02 | 5.314 | 20 | residue |
| 8.158631 d | 644.2 | 1.54 | 5.21 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-348 b, K2-348 c subtracted; 3,231 points over 79.4529 d, white noise 129.3 ppm; periods 0.5 to 39.726 d; the periodogram's noise floor is SNR 5.1. Listed: 36.56031 d (1642 ppm, SNR 25.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.56031 d | 1642 | 3.81 | 25.38 | 2 | threshold (single event: one transit carries 51% of the SNR²) |
| 18.27878 d | 1287 | 3.14 | 24.08 | 5 | alias (inconsistent depths: χ²/dof 26.7; odd/even depths differ by 8.9σ; odd/even depths differ by 9.4σ (1713 and 733 ppm): an eclipsing binary at 36.5576 d?) |
| 9.141832 d | 628.7 | 3.73 | 18.14 | 9 | alias (inconsistent depths: χ²/dof 52.4; odd/even depths differ by 15.9σ; odd/even depths differ by 15.8σ (40 and 1141 ppm): an eclipsing binary at 18.2837 d?) |
| 12.18734 d | 665.1 | 3.53 | 16.75 | 6 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 73.2) |
| 21.85975 d | 1446 | 1.75 | 16.71 | 2 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 1, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 12.6σ (181 and 2322 ppm): an eclipsing binary at 43.7195 d?) |

![Periodogram, K2](figures/residual_k2.svg)
