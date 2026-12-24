# K2-367

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo206055981 | 1 | 29 min | 3,041 | 2456977 to 2457046 |

## K2-367 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | 3 | 10.6 | 0.03212 +0.00150 −0.00146 | 89.64 +0.26 −0.36 | 0.270 +0.220 −0.195 | 42.38 +2.63 −3.75 | 3.669 +0.151 −0.157 | 1032 +99 −92 | ok, 3 windows |

**All missions on one line:** 3 times over 0.1 yr; T0 2457038.645458 ± 0.015000, P 20.63645293 ± 1.8e-2 d; χ²ᵣ 15.03, scatter 25.46 min (median error 10.6 min). No flag.

![O − C of K2-367 b](figures/K2-367_b_oc.svg)

![K2-367 b folded, K2](figures/K2-367_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-367 b subtracted; 2,967 points over 69.0797 d, white noise 173.1 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 7.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.041411 d | 132.7 | 1.13 | 6.369 | 16 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 30.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 4.7σ (44 and 239 ppm): an eclipsing binary at 2.0828 d?) |
| 0.8378341 d | 115.9 | 0.961 | 5.908 | 0 |  (0 transits with data) |
| 0.8171233 d | 125.9 | 0.812 | 5.621 | 0 |  (0 transits with data) |
| 0.8993189 d | 108.2 | 1.13 | 5.502 | 20 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 30.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 3.7σ (71 and 213 ppm): an eclipsing binary at 1.7986 d?) |
| 1.021464 d | 107.8 | 1.34 | 5.439 | 37 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 30.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.0σ (30 and 191 ppm): an eclipsing binary at 2.0429 d?) |

![Periodogram, K2](figures/residual_k2.svg)
