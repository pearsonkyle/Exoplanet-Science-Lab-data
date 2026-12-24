# K2-167

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 69747919 | 5 | 2 min | 72,958 | 2458354 to 2460933 |
| K2 | ktwo205904628 | 1 | 29 min | 3,100 | 2456977 to 2457046 |

## K2-167 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | folded (SNR 13.8) | — | 0.01550 +0.00062 −0.00064 | 86.66 +0.30 −0.32 | 0.784 +0.030 −0.039 | 13.40 +0.80 −0.72 | 3.672 +0.164 −0.138 | 240 +20 −19 | ok, 10 windows |
| K2 | 7 | 7 | 17 | 0.01402 +0.00051 −0.00049 | 88.04 +1.24 −1.36 | 0.275 +0.167 −0.174 | 13.35 +0.61 −0.63 | 3.716 +0.146 −0.172 | 197 +15 −14 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 17 transits folded at one period: T0 2459644.20364 ± 0.00297, P 9.9785319 ± 0.0000398 d, 212 ppm in the fold.

**All missions on one line:** 7 times over 0.2 yr; T0 2456999.880864 ± 0.009310, P 9.97611210 ± 4.7e-3 d; χ²ᵣ 7.657, scatter 41.75 min (median error 17 min). Flags: excess scatter.

![O − C of K2-167 b](figures/K2-167_b_oc.svg)

![K2-167 b folded, TESS](figures/K2-167_b_tess_fold.svg)

![K2-167 b folded, K2](figures/K2-167_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-167 b subtracted; 72,643 points over 2579.22 d, white noise 346.7 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.54875 d | 396.6 | 2 | 9.812 | 3 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 29.6; odd/even depths differ by 7.6σ; odd/even depths differ by 7.5σ (741 and 129 ppm): an eclipsing binary at 55.0975 d?) |
| 13.76539 d | 186.5 | 2.51 | 8.526 | 6 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 14.9; odd/even depths differ by 5.9σ; odd/even depths differ by 5.7σ (325 and 75 ppm): an eclipsing binary at 27.5308 d?) |
| 30.37785 d | 529.2 | 0.794 | 8.289 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 81, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.9σ (1101 and 177 ppm): an eclipsing binary at 60.7557 d?) |
| 12.2377 d | 174.6 | 2.85 | 8.034 | 6 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 17.0) |
| 22.79898 d | 381.5 | 0.95 | 7.969 | 3 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 108, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.5σ (62 and 533 ppm): an eclipsing binary at 45.5980 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-167 b subtracted; 3,044 points over 68.9571 d, white noise 44.57 ppm; periods 0.5 to 34.479 d; the periodogram's noise floor is SNR 3.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.12188 d | 273.3 | 1.27 | 10.7 | 1 |  (1 transit with data; odd/even depths differ by 6.0σ (53 and 388 ppm): an eclipsing binary at 52.2438 d?) |
| 33.07404 d | 610.1 | 1.38 | 10.63 | 0 |  (0 transits with data) |
| 18.08064 d | 296.5 | 1.01 | 9.769 | 1 |  (1 transit with data) |
| 11.80162 d | 144.9 | 1.93 | 8.111 | 5 | residue (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 4, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ (106 and 259 ppm): an eclipsing binary at 23.6032 d?) |
| 11.15736 d | 135.7 | 1.38 | 8.04 | 3 | candidate |

![Periodogram, K2](figures/residual_k2.svg)
