# K2-377

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422325510 | 1 | 2 min | 11,459 | 2460775 to 2460799 |
| K2 | ktwo212530118 | 1 | 29 min | 3,413 | 2457217 to 2457296 |

## K2-377 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.58) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 5 | 13.6 | 0.02355 +0.00127 −0.00113 | 89.43 +0.36 −0.58 | 0.309 +0.249 −0.191 | 30.68 +2.32 −3.59 | 3.075 +0.169 −0.171 | 555 +62 −52 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.58; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457281.479007 ± 0.004910, P 12.83550584 ± 3.7e-3 d; χ²ᵣ 1.822, scatter 23.13 min (median error 13.6 min). No flag.

![O − C of K2-377 b](figures/K2-377_b_oc.svg)

![K2-377 b folded, K2](figures/K2-377_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-377 b subtracted; 11,384 points over 23.7109 d, white noise 5853 ppm; periods 0.5 to 10.52 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.603396 d | 4174 | 0.425 | 5.818 | 7 | candidate |
| 0.8632311 d | 1991 | 0.641 | 5.617 | 19 | candidate |
| 2.909699 d | 4111 | 0.478 | 5.139 | 5 | candidate |
| 4.787997 d | 3109 | 1.76 | 4.96 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 5.663816 d | 3905 | 1.18 | 4.873 | 2 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-377 b subtracted; 3,327 points over 78.8259 d, white noise 197.5 ppm; periods 0.5 to 39.413 d; the periodogram's noise floor is SNR 4.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.756379 d | 246.4 | 0.748 | 5.977 | 0 |  (0 transits with data) |
| 0.7555012 d | 105.9 | 1.59 | 5.366 | 81 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 9.1σ (-62 and 296 ppm): an eclipsing binary at 1.5110 d?) |
| 0.5314197 d | 90.39 | 0.949 | 4.378 | 0 |  (0 transits with data) |
| 1.000998 d | 123.8 | 0.88 | 4.158 | 0 |  (0 transits with data) |
| 0.6948038 d | 113.7 | 0.533 | 3.751 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
