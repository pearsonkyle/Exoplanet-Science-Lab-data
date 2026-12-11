# K2-65

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38200266 | 1 | 2 min | 15,891 | 2460803 to 2460828 |
| K2 | ktwo206144956 | 1 | 29 min | 3,109 | 2456977 to 2457046 |

## K2-65 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.29) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 5.17 | 0.02049 +0.00104 −0.00113 | 88.70 +0.71 −0.49 | 0.613 +0.125 −0.280 | 27.30 +4.84 −3.88 | 2.893 +0.100 −0.099 | 420 +44 −45 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.29; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.1 yr; T0 2457011.619557 ± 0.003730, P 12.64855239 ± 2.6e-3 d; χ²ᵣ 6.273, scatter 10.1 min (median error 5.17 min). Flags: excess scatter.

![O − C of K2-65 b](figures/K2-65_b_oc.svg)

![K2-65 b folded, K2](figures/K2-65_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-65 b subtracted; 15,818 points over 24.8774 d, white noise 950.7 ppm; periods 0.5 to 12.439 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.29237 d | 784.2 | 1 | 5.511 | 2 | unstable (single event: one transit carries 54% of the SNR²) |
| 4.968274 d | 430.7 | 1.17 | 5.13 | 5 | candidate |
| 0.8563802 d | 286.4 | 0.488 | 5.029 | 26 | candidate |
| 3.676853 d | 290.2 | 2.28 | 5.005 | 7 | candidate |
| 2.637862 d | 406.1 | 0.869 | 4.977 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-65 b subtracted; 3,060 points over 69.0796 d, white noise 43.18 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.26863 d | 140 | 7.74 | 9.796 | 2 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (211 and 65 ppm): an eclipsing binary at 50.5373 d?) |
| 32.66575 d | 221.6 | 3.01 | 8.912 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 22.0443 d | 77.82 | 8.12 | 8.61 | 4 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 20.7; odd/even depths differ by 6.9σ; odd/even depths differ by 6.9σ (14 and 139 ppm): an eclipsing binary at 44.0886 d?) |
| 7.777065 d | 146.1 | 0.933 | 7.131 | 0 |  (0 transits with data) |
| 8.938327 d | 71.46 | 4.57 | 7.131 | 8 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 5, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

