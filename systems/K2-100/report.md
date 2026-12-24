# K2-100

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 307733361 | 5 | 2 min, 3 min | 63,594 | 2459500 to 2461062 |
| K2 | ktwo211990866 | 2 | 29 min, 59 s | 73,758 | 2457140 to 2458302 |

## K2-100 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | folded (SNR 12.3) | — | 0.02967 +0.00162 −0.00148 | 80.98 +0.86 −0.75 | 0.788 +0.034 −0.049 | 5.01 +0.24 −0.21 | 1.715 +0.106 −0.081 | 880 +99 −86 | ok, 56 windows |
| K2 | 71 | 53 | 3.79 | 0.03029 +0.00043 −0.00040 | 80.89 +0.59 −0.60 | 0.804 +0.019 −0.022 | 5.08 +0.20 −0.20 | 1.652 +0.021 −0.020 | 918 +26 −24 | ok, 53 windows |

TESS: too shallow to time transit by transit; all 66 transits folded at one period: T0 2460280.96865 ± 0.0011, P 1.6739259 ± 0.00000407 d, 1020 ppm in the fold.

**All missions on one line:** 53 times over 3.2 yr; T0 2457780.150273 ± 0.000319, P 1.67390480 ± 9.7e-7 d; χ²ᵣ 1.438, scatter 6.19 min (median error 3.79 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3109 ± 1950 ms/yr (ΔBIC 0.3338).

![O − C of K2-100 b](figures/K2-100_b_oc.svg)

![K2-100 b folded, TESS](figures/K2-100_b_tess_fold.svg)

![K2-100 b folded, K2](figures/K2-100_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-100 b subtracted; 63,349 points over 1561.94 d, white noise 1051 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.878 d | 3333 | 4.22 | 6.221 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 17.83372 d | 1445 | 6.38 | 5.765 | 5 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 3, 4.6σ; another planet's transit or a gap's edge?)) |
| 26.73904 d | 1626 | 7.3 | 5.761 | 4 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 2, 4.1σ; another planet's transit or a gap's edge?)) |
| 19.11343 d | 1513 | 6.53 | 5.672 | 5 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.7σ (2977 and 909 ppm): an eclipsing binary at 38.2269 d?) |
| 32.14689 d | 1733 | 7.76 | 5.412 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-100 b subtracted; 73,098 points over 1162.67 d, white noise 111.4 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 8.17. Listed: 47.06376 d (1825 ppm, SNR 16.55, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.61155 d | 1772 | 8.85 | 17.79 | 4 | residue (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, -5.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.931, 59% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 38.16421 d | 1624 | 10.5 | 17.08 | 4 | residue (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 11.9; odd/even depths differ by 4.5σ; odd/even depths differ by 4.8σ (1256 and 2197 ppm): an eclipsing binary at 76.3284 d?) |
| 47.06376 d | 1825 | 6.9 | 16.55 | 3 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, -4.8σ; another planet's transit or a gap's edge?); odd/even transits offset by 109.0 min (3.6σ): an eccentric eclipsing binary at 94.1275 d?) |
| 23.55096 d | 1952 | 3.28 | 15.73 | 6 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 18.7; odd/even depths differ by 7.3σ; odd/even depths differ by 6.9σ (2346 and -65 ppm): an eclipsing binary at 47.1019 d?) |
| 54.51835 d | 2178 | 9.66 | 15.46 | 3 | residue (single event: one transit carries 82% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)
