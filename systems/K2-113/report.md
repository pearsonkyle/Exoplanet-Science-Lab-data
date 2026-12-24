# K2-113

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376939759 | 3 | 2 min | 41,622 | 2459448 to 2460233 |
| K2 | ktwo220504338 | 1 | 29 min | 3,312 | 2457393 to 2457471 |

## K2-113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 6.23 | 0.09279 +0.00227 −0.00235 | 86.04 +0.22 −0.22 | 0.770 +0.024 −0.024 | 11.16 +0.33 −0.31 | 3.096 +0.071 −0.072 | 8610 +425 −431 | ok, 10 windows |
| K2 | 13 | 12 | 1.55 | 0.09099 +0.00075 −0.00074 | 86.07 +0.19 −0.17 | 0.771 +0.016 −0.018 | 11.25 +0.30 −0.28 | 3.058 +0.034 −0.032 | 8280 +138 −134 | ok, 12 windows |

**All missions on one line:** 22 times over 7.8 yr; T0 2457561.597355 ± 0.000290, P 5.81760496 ± 3.4e-6 d; χ²ᵣ 1.264, scatter 4.542 min (median error 3.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 181.5 ± 544 ms/yr (ΔBIC 2.951).

![O − C of K2-113 b](figures/K2-113_b_oc.svg)

![K2-113 b folded, TESS](figures/K2-113_b_tess_fold.svg)

![K2-113 b folded, K2](figures/K2-113_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-113 b subtracted; 41,450 points over 784.996 d, white noise 6774 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.631477 d | 3657 | 1.23 | 6.894 | 6 | unstable (single event: one transit carries 60% of the SNR²) |
| 13.26741 d | 3579 | 1.52 | 6.87 | 5 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 2, 3.9σ; another planet's transit or a gap's edge?)) |
| 14.46946 d | 3547 | 1.25 | 6.724 | 6 | candidate (single event: one transit carries 63% of the SNR²) |
| 21.89067 d | 4160 | 2.37 | 6.336 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 8.630204 d | 2006 | 2.48 | 6.243 | 8 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 3, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-113 b subtracted; 3,234 points over 77.5385 d, white noise 271.7 ppm; periods 0.5 to 38.769 d; the periodogram's noise floor is SNR 4.87. Listed: 19.74881 d (3700 ppm, SNR 19.77, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.74881 d | 3700 | 2.47 | 19.77 | 2 | threshold (single event: one transit carries 76% of the SNR²) |
| 28.82281 d | 3182 | 2.39 | 18.74 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 2, -10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.3σ (4468 and 1999 ppm): an eclipsing binary at 57.6456 d?) |
| 25.3626 d | 4212 | 2.29 | 17.97 | 1 |  (1 transit with data) |
| 27.31724 d | 4577 | 2.16 | 17.69 | 1 |  (1 transit with data) |
| 20.72595 d | 4669 | 1.8 | 17.48 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
