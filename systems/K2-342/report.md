# K2-342

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197215129 | 5 | 2 min, 3 min | 64,292 | 2459500 to 2461063 |
| K2 | ktwo212058012 | 1 | 29 min | 3,505 | 2458096 to 2458175 |

## K2-342 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 5.2) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 7 | 5.78 | 0.01690 +0.00040 −0.00040 | 88.34 +0.22 −0.19 | 0.575 +0.048 −0.061 | 19.89 +0.69 −0.65 | 3.719 +0.109 −0.088 | 286 +14 −14 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2458133.790075 ± 0.001770, P 11.55993051 ± 1.0e-3 d; χ²ᵣ 1.392, scatter 6.459 min (median error 5.78 min). No flag.

![O − C of K2-342 b](figures/K2-342_b_oc.svg)

![K2-342 b folded, K2](figures/K2-342_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-342 b subtracted; 64,043 points over 1562.32 d, white noise 1539 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.52031 d | 973.5 | 1.06 | 6.293 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 56.70802 d | 615.7 | 5 | 6.249 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 23.07797 d | 939.7 | 1.07 | 6.039 | 4 | alias (single event: one transit carries 55% of the SNR²) |
| 14.7937 d | 671.7 | 1.43 | 5.582 | 5 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.843832 d | 309.2 | 0.606 | 5.308 | 50 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-342 b subtracted; 3,412 points over 79.2078 d, white noise 56.29 ppm; periods 0.5 to 39.604 d; the periodogram's noise floor is SNR 8.71. Listed: 38.41121 d (1379 ppm, SNR 45.63, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.41121 d | 1379 | 3.62 | 45.63 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 1, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 16.4σ (596 and 1518 ppm): an eclipsing binary at 76.8224 d?; odd/even transits offset by 60.9 min (8.4σ): an eccentric eclipsing binary at 76.8224 d?) |
| 37.44588 d | 1396 | 2.3 | 39.89 | 1 | alias (1 transit with data) |
| 33.50903 d | 1373 | 2.31 | 39.77 | 1 | alias (1 transit with data) |
| 39.14339 d | 1373 | 2.34 | 39.76 | 1 | alias (1 transit with data) |
| 29.02973 d | 1121 | 3.08 | 39.63 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.8σ; odd/even depths differ by 19.5σ (1536 and 330 ppm): an eclipsing binary at 58.0595 d?) |

![Periodogram, K2](figures/residual_k2.svg)

