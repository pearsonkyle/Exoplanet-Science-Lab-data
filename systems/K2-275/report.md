# K2-275

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 332022997 | 5 | 2 min, 3 min | 64,107 | 2459500 to 2461062 |
| K2 | ktwo212012119 | 2 | 29 min, 59 s | 75,464 | 2457140 to 2458302 |

## K2-275 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | folded (SNR 11.7) | — | 0.03121 +0.00130 −0.00137 | 88.70 +0.79 −0.62 | 0.282 +0.131 −0.171 | 12.34 +0.18 −0.18 | 2.014 +0.066 −0.087 | 974 +83 −83 | ok, 31 windows |
| K2 | 36 | 26 | 3.84 | 0.02926 +0.00053 −0.00052 | 88.20 +0.25 −0.23 | 0.389 +0.044 −0.052 | 12.36 +0.18 −0.20 | 1.935 +0.028 −0.024 | 856 +31 −30 | ok, 26 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2460282.01768 ± 0.00167, P 3.2809679 ± 0.0000121 d, 961 ppm in the fold.

**All missions on one line:** 26 times over 3.2 yr; T0 2457932.846082 ± 0.000527, P 3.28096921 ± 3.4e-6 d; χ²ᵣ 1.128, scatter 8.361 min (median error 3.84 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1492 ± 6150 ms/yr (ΔBIC 3.192).

![O − C of K2-275 b](figures/K2-275_b_oc.svg)

![K2-275 b folded, TESS](figures/K2-275_b_tess_fold.svg)

![K2-275 b folded, K2](figures/K2-275_b_k2_fold.svg)

## K2-275 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | folded (SNR 8.56) | — | 0.03325 +0.00259 −0.00226 | 88.92 +0.54 −0.41 | 0.436 +0.168 −0.215 | 23.19 +0.33 −0.33 | 2.608 +0.183 −0.271 | 1106 +179 −145 | ok, 9 windows |
| K2 | 13 | folded (SNR 9.71) | — | 0.02685 +0.00167 −0.00182 | 88.48 +0.16 −0.14 | 0.613 +0.056 −0.062 | 23.17 +0.33 −0.37 | 2.297 +0.114 −0.128 | 721 +93 −94 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 14 transits folded at one period: T0 2460281.74073 ± 0.00278, P 8.4389043 ± 0.000052 d, 1140 ppm in the fold.

K2: too shallow to time transit by transit; all 17 transits folded at one period: T0 2457724.76200 ± 0.00142, P 8.4387832 ± 0.0000358 d, 812 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-275 c folded, TESS](figures/K2-275_c_tess_fold.svg)

![K2-275 c folded, K2](figures/K2-275_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-275 b, K2-275 c subtracted; 63,863 points over 1562.02 d, white noise 2097 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.22622 d | 2279 | 4.89 | 12.48 | 2 | untested (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 14, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (2881 and 1623 ppm): an eclipsing binary at 108.4524 d?) |
| 59.39338 d | 4620 | 0.884 | 10.98 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 54.82466 d | 4620 | 0.884 | 10.98 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 26.39708 d | 4663 | 0.865 | 10.94 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 41.46638 d | 1561 | 4.89 | 10.43 | 3 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 28.7) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-275 b, K2-275 c subtracted; 75,055 points over 1162.44 d, white noise 234.4 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 9.75. Listed: 79.06599 d (7954 ppm, SNR 41.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.60438 d | 10490 | 0.97 | 46.27 | 1 | alias (1 transit with data) |
| 77.26148 d | 9423 | 1.35 | 43.03 | 1 | alias (1 transit with data) |
| 83.20467 d | 9515 | 1.35 | 42.93 | 1 | untested (1 transit with data) |
| 52.80451 d | 8752 | 1.24 | 42.91 | 1 | alias (1 transit with data; odd/even depths differ by 16.8σ (10033 and 3276 ppm): an eclipsing binary at 105.6090 d?; odd/even transits offset by 36.3 min (18.9σ): an eccentric eclipsing binary at 105.6090 d?) |
| 79.06599 d | 7954 | 1.35 | 41.68 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -12.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

