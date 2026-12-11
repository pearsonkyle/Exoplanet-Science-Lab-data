# K2-406

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 292202337 | 3 | 2 min | 45,021 | 2458600 to 2460800 |
| K2 | ktwo249223471 | 1 | 29 min | 3,829 | 2457989 to 2458077 |

## K2-406 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 1.35 | 0.05056 +0.00155 −0.00137 | 86.79 +0.33 −0.27 | 0.913 +0.014 −0.022 | 16.30 +1.49 −1.00 | 5.507 +0.129 −0.153 | 2556 +160 −137 | ok, 2 windows |
| K2 | 3 | 3 | 1.02 | 0.04305 +0.00098 −0.00068 | 89.36 +0.35 −0.34 | 0.399 +0.156 −0.210 | 35.83 +2.48 −3.24 | 4.638 +0.057 −0.045 | 1853 +85 −58 | ok, 3 windows |

**All missions on one line:** 5 times over 3.6 yr; T0 2458258.426991 ± 0.000401, P 22.54879271 ± 2.1e-5 d; χ²ᵣ 1.652, scatter 0.9264 min (median error 1.05 min). No flag.

![O − C of K2-406 b](figures/K2-406_b_oc.svg)

![K2-406 b folded, TESS](figures/K2-406_b_tess_fold.svg)

![K2-406 b folded, K2](figures/K2-406_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-406 b, TOI-4630.01 subtracted; 44,847 points over 2200 d, white noise 648.2 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 5.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.21343 d | 854.8 | 5.48 | 14.67 | 2 | untested (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 17, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 7.5σ (1470 and 536 ppm): an eclipsing binary at 86.4269 d?) |
| 38.66465 d | 854.9 | 5.48 | 14.67 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 19, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 7.5σ (1468 and 536 ppm): an eclipsing binary at 77.3293 d?) |
| 34.9823 d | 855.1 | 5.48 | 14.67 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 21, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 7.5σ (1469 and 536 ppm): an eclipsing binary at 69.9646 d?) |
| 45.91372 d | 855.5 | 5.06 | 14.37 | 2 | untested (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 16, 5.3σ; another planet's transit or a gap's edge?)) |
| 40.8122 d | 855.5 | 5.06 | 14.37 | 2 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 18, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-406 b, TOI-4630.01 subtracted; 3,753 points over 87.7956 d, white noise 37.16 ppm; periods 0.5 to 43.898 d; the periodogram's noise floor is SNR 3.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.53363 d | 255.2 | 2.91 | 11.94 | 3 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?)) |
| 30.91935 d | 379.9 | 3.44 | 11.57 | 1 |  (1 transit with data) |
| 21.7014 d | 197.3 | 2.85 | 10.53 | 4 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (132 and 264 ppm): an eclipsing binary at 43.4028 d?) |
| 27.20319 d | 215.8 | 3.07 | 10.07 | 3 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.8σ (61 and 317 ppm): an eclipsing binary at 54.4064 d?) |
| 19.47424 d | 209.5 | 2.99 | 9.816 | 4 | unstable (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.6σ (89 and 279 ppm): an eclipsing binary at 38.9485 d?) |

![Periodogram, K2](figures/residual_k2.svg)

