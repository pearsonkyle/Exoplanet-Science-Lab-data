# K2-214

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 344657681 | 3 | 2 min | 42,129 | 2459448 to 2460233 |
| K2 | ktwo220376054 | 1 | 29 min | 3,402 | 2457392 to 2457471 |

## K2-214 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 9 | 7.15 | 0.01837 +0.00047 −0.00052 | 87.70 +0.32 −0.31 | 0.583 +0.054 −0.065 | 14.54 +0.60 −0.62 | 3.790 +0.103 −0.116 | 338 +17 −19 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 0.2 yr; T0 2457430.981321 ± 0.003270, P 8.59673871 ± 1.3e-3 d; χ²ᵣ 3.557, scatter 12.01 min (median error 7.15 min). Flags: excess scatter.

![O − C of K2-214 b](figures/K2-214_b_oc.svg)

![K2-214 b folded, K2](figures/K2-214_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-214 b subtracted; 41,941 points over 785.283 d, white noise 2033 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.82876 d | 2278 | 1.28 | 7.597 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 38.06308 d | 2322 | 1.39 | 7.569 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 28.92821 d | 1804 | 1.16 | 7.387 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 26.78381 d | 2663 | 1.93 | 7.337 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 38.55702 d | 1368 | 1.78 | 6.939 | 3 | untested (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-214 b subtracted; 3,338 points over 78.6008 d, white noise 65.78 ppm; periods 0.5 to 39.3 d; the periodogram's noise floor is SNR 4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.93908 d | 800.5 | 1.89 | 15.17 | 1 | alias (1 transit with data) |
| 28.22788 d | 754.6 | 4.64 | 15 | 1 |  (1 transit with data) |
| 29.08854 d | 775.7 | 4.3 | 14.79 | 1 | alias (1 transit with data) |
| 27.47123 d | 720.4 | 1.68 | 11.93 | 1 | residue (1 transit with data) |
| 17.43038 d | 339.2 | 1.77 | 11.23 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.0σ (60 and 431 ppm): an eclipsing binary at 34.8608 d?) |

![Periodogram, K2](figures/residual_k2.svg)

