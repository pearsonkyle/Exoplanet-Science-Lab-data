# KPS-1

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 99834717 | 7 | 30 min, 2 min | 89,204 | 2458683 to 2460367 |

## KPS-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | 85 | 1.75 | 0.10725 +0.00114 −0.00124 | 84.15 +0.45 −0.44 | 0.696 +0.028 −0.033 | 6.83 +0.24 −0.22 | 1.658 +0.019 −0.018 | 11502 +246 −264 | ok, 85 windows |

**All missions on one line:** 85 times over 4.6 yr; T0 2459613.975345 ± 0.000134, P 1.70632465 ± 4.1e-7 d; χ²ᵣ 0.7238, scatter 1.81 min (median error 1.75 min). No flag.

No period stands out in the O − C.

Period change (not significant): 32.36 ± 50.5 ms/yr (ΔBIC 4.032).

![O − C of KPS-1 b](figures/KPS-1_b_oc.svg)

![KPS-1 b folded, TESS](figures/KPS-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KPS-1 b subtracted; 88,797 points over 1684.06 d, white noise 3734 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.89896 d | 2423 | 6.38 | 8.556 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 55.1773 d | 1458 | 6.38 | 7.773 | 3 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 3, -2.9σ; another planet's transit or a gap's edge?)) |
| 44.32501 d | 1899 | 5.87 | 7.709 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 82.76458 d | 1507 | 6.43 | 7.605 | 3 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (1969 and 306 ppm): an eclipsing binary at 165.5292 d?) |
| 78.24008 d | 1736 | 3.55 | 7.027 | 3 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

