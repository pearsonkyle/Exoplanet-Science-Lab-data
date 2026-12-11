# K2-265

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 146364192 | 5 | 30 min, 2 min | 55,439 | 2458354 to 2460829 |
| K2 | ktwo206011496 | 1 | 29 min | 3,152 | 2456977 to 2457046 |

## K2-265 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | folded (SNR 10.6) | — | 0.01702 +0.00089 −0.00090 | 88.14 +1.22 −1.10 | 0.255 +0.144 −0.165 | 7.83 +0.27 −0.29 | 2.260 +0.086 −0.086 | 290 +31 −30 | ok, 38 windows |
| K2 | 29 | 28 | 5.12 | 0.01683 +0.00035 −0.00035 | 86.49 +0.55 −0.49 | 0.543 +0.055 −0.068 | 7.88 +0.31 −0.29 | 2.256 +0.059 −0.047 | 283 +12 −12 | ok, 28 windows |

TESS: too shallow to time transit by transit; all 55 transits folded at one period: T0 2459592.44345 ± 0.00228, P 2.3691522 ± 0.00000755 d, 293 ppm in the fold.

**All missions on one line:** 28 times over 0.2 yr; T0 2457010.073796 ± 0.000773, P 2.36897261 ± 1.0e-4 d; χ²ᵣ 1.381, scatter 5.795 min (median error 5.12 min). No flag.

No period stands out in the O − C.

![O − C of K2-265 b](figures/K2-265_b_oc.svg)

![K2-265 b folded, TESS](figures/K2-265_b_tess_fold.svg)

![K2-265 b folded, K2](figures/K2-265_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-265 b subtracted; 55,174 points over 2474.4 d, white noise 1222 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 6.88. Listed: 44.81025 d (1593 ppm, SNR 12.13, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.00915 d | 1728 | 10.9 | 12.15 | 2 | alias (single event: one transit carries 94% of the SNR²) |
| 44.81025 d | 1593 | 9.98 | 12.13 | 2 | candidate (single event: one transit carries 93% of the SNR²; odd/even depths differ by 5.4σ (1934 and 704 ppm): an eclipsing binary at 89.6205 d?) |
| 42.86402 d | 1416 | 2.2 | 10.96 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 25, -3.5σ; another planet's transit or a gap's edge?)) |
| 51.43704 d | 1294 | 2.19 | 10.81 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 21, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 3.7σ (769 and 1671 ppm): an eclipsing binary at 102.8741 d?) |
| 64.72723 d | 1101 | 3.08 | 10.61 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.1σ (1791 and 501 ppm): an eclipsing binary at 129.4545 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-265 b subtracted; 3,118 points over 69.0799 d, white noise 62.99 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.23849 d | 144.4 | 6.04 | 7.126 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 20.50529 d | 151.8 | 3.43 | 6.983 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 4.728502 d | 98.25 | 1.45 | 6.882 | 11 | alias (one transit deviates (epoch 1, 3.1σ; another planet's transit or a gap's edge?)) |
| 17.35158 d | 104.1 | 5.97 | 6.565 | 3 | candidate (single event: one transit carries 65% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.5σ (46 and 148 ppm): an eclipsing binary at 34.7032 d?) |
| 13.41495 d | 167.8 | 1.21 | 6.554 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

