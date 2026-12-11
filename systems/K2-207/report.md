# K2-207

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257571543 | 3 | 2 min | 39,385 | 2459448 to 2460233 |
| K2 | ktwo220218012 | 1 | 29 min | 3,311 | 2457392 to 2457471 |

## K2-207 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.81) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 5 | 8.43 | 0.02725 +0.00122 −0.00109 | 89.39 +0.43 −0.49 | 0.253 +0.182 −0.179 | 23.56 +1.19 −1.28 | 3.981 +0.175 −0.166 | 743 +68 −58 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.81; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457428.617874 ± 0.004150, P 12.48407125 ± 2.2e-3 d; χ²ᵣ 2.253, scatter 13.82 min (median error 8.43 min). No flag.

![O − C of K2-207 b](figures/K2-207_b_oc.svg)

![K2-207 b folded, K2](figures/K2-207_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-207 b subtracted; 39,211 points over 785.301 d, white noise 4478 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.709476 d | 1719 | 0.614 | 5.897 | 16 | candidate |
| 1.854737 d | 1177 | 0.625 | 5.78 | 32 | candidate |
| 1.418355 d | 903.7 | 0.761 | 5.405 | 39 | candidate |
| 1.267884 d | 745.9 | 1.02 | 5.382 | 43 | candidate |
| 2.987244 d | 975.6 | 1.4 | 5.267 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-207 b subtracted; 3,210 points over 78.519 d, white noise 194.6 ppm; periods 0.5 to 39.259 d; the periodogram's noise floor is SNR 3.54. Listed: 34.8629 d (1320 ppm, SNR 12.84, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.8629 d | 1320 | 2.35 | 12.84 | 2 | threshold (single event: one transit carries 63% of the SNR²) |
| 17.43099 d | 1001 | 2.42 | 11.52 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 1, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.6σ (308 and 1284 ppm): an eclipsing binary at 34.8620 d?) |
| 21.52871 d | 936.7 | 3.48 | 10.64 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (1456 and 501 ppm): an eclipsing binary at 43.0574 d?) |
| 37.5013 d | 925.4 | 2.89 | 9.943 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 2, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 5.8σ (1482 and 410 ppm): an eclipsing binary at 75.0026 d?) |
| 8.830122 d | 983.3 | 0.888 | 9.831 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

