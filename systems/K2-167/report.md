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

**TESS:** K2-167 b subtracted; 72,629 points over 2579.21 d, white noise 347.2 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 6.09. Listed: 55.07132 d (504.4 ppm, SNR 11.85, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.07132 d | 504.4 | 2.97 | 11.85 | 2 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 44, 2.8σ; another planet's transit or a gap's edge?)) |
| 27.53529 d | 307.6 | 3.04 | 9.947 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.6σ (499 and 86 ppm): an eclipsing binary at 55.0706 d?) |
| 30.39863 d | 544.9 | 0.934 | 9.593 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 81, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 6.5σ (1091 and 275 ppm): an eclipsing binary at 60.7973 d?) |
| 13.76541 d | 191.6 | 2.3 | 8.508 | 6 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 12.6; odd/even depths differ by 5.4σ; odd/even depths differ by 5.6σ (332 and 78 ppm): an eclipsing binary at 27.5308 d?) |
| 12.23699 d | 225 | 1.53 | 8.291 | 6 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 15.1; odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (419 and 139 ppm): an eclipsing binary at 24.4740 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-167 b subtracted; 3,044 points over 68.9571 d, white noise 44.56 ppm; periods 0.5 to 34.479 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.12188 d | 273.2 | 1.27 | 10.69 | 1 |  (1 transit with data; odd/even depths differ by 6.0σ (52 and 388 ppm): an eclipsing binary at 52.2438 d?) |
| 33.07404 d | 610.5 | 1.38 | 10.63 | 0 |  (0 transits with data) |
| 18.08064 d | 296.5 | 1.01 | 9.769 | 1 |  (1 transit with data) |
| 11.80162 d | 144.8 | 1.93 | 8.091 | 5 | residue (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 4, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ (105 and 260 ppm): an eclipsing binary at 23.6032 d?) |
| 11.15736 d | 135.6 | 1.38 | 8.055 | 3 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

