# K2-212

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 388811663 | 3 | 2 min | 41,820 | 2459448 to 2460233 |
| K2 | ktwo220321605 | 1 | 29 min | 3,369 | 2457392 to 2457471 |

## K2-212 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | folded (SNR 7.51) | — | 0.03608 +0.00277 −0.00302 | 88.65 +0.50 −0.32 | 0.576 +0.098 −0.177 | 24.62 +2.01 −1.81 | 2.631 +0.151 −0.160 | 1302 +207 −209 | ok, 5 windows |
| K2 | 7 | 7 | 2.17 | 0.03873 +0.00077 −0.00080 | 88.55 +0.32 −0.25 | 0.621 +0.061 −0.098 | 24.43 +1.99 −1.53 | 2.549 +0.046 −0.046 | 1500 +60 −61 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 8 transits folded at one period: T0 2459838.76227 ± 0.00361, P 9.7957103 ± 0.000156 d, 1270 ppm in the fold.

**All missions on one line:** 7 times over 0.2 yr; T0 2457429.027078 ± 0.000848, P 9.79590489 ± 4.7e-4 d; χ²ᵣ 2.604, scatter 6.086 min (median error 2.17 min). No flag.

![O − C of K2-212 b](figures/K2-212_b_oc.svg)

![K2-212 b folded, TESS](figures/K2-212_b_tess_fold.svg)

![K2-212 b folded, K2](figures/K2-212_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-212 b subtracted; 41,664 points over 785.246 d, white noise 2934 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.05. Listed: 34.41202 d (3301 ppm, SNR 12.52, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.41202 d | 3301 | 1.9 | 12.52 | 3 | candidate |
| 36.13249 d | 3764 | 1.61 | 10.95 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 38.0342 d | 3765 | 1.61 | 10.94 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 11.47067 d | 2218 | 1.63 | 10.27 | 5 | alias (inconsistent depths: χ²/dof 14.6; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (3680 and 1346 ppm): an eclipsing binary at 22.9413 d?) |
| 31.54407 d | 2911 | 1.36 | 9.83 | 3 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 1, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (1141 and 3921 ppm): an eclipsing binary at 63.0881 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-212 b subtracted; 3,289 points over 78.6009 d, white noise 97.27 ppm; periods 0.5 to 39.3 d; the periodogram's noise floor is SNR 3.93. Listed: 35.11057 d (397.9 ppm, SNR 12.05, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.11057 d | 397.9 | 5.57 | 12.05 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 35.82773 d | 360.3 | 5.19 | 11.1 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 19.98792 d | 302.4 | 3.08 | 9.285 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 2, -5.7σ; another planet's transit or a gap's edge?)) |
| 30.1639 d | 259 | 7.07 | 8.999 | 2 | candidate (single event: one transit carries 88% of the SNR²) |
| 9.247717 d | 127 | 4.03 | 7.435 | 8 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 9.5; odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (216 and 53 ppm): an eclipsing binary at 18.4954 d?) |

![Periodogram, K2](figures/residual_k2.svg)

