# K2-282

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266030192 | 3 | 2 min | 41,587 | 2459448 to 2460233 |
| K2 | ktwo220554210 | 1 | 29 min | 3,270 | 2457393 to 2457471 |

## EPIC 220554210 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| K2 | 106 | folded (SNR 11.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 111 transits folded at one period: T0 2457431.54847 ± 0.00134, P 0.7053300 ± 0.0000418 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-282 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.09) | — | — | — | — | — | — | — | not run |
| K2 | 17 | 16 | 12.2 | 0.02794 +0.00079 −0.00082 | 88.49 +0.89 −0.76 | 0.285 +0.126 −0.166 | 10.72 +0.36 −0.40 | 2.925 +0.090 −0.086 | 781 +45 −45 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.09; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 0.2 yr; T0 2457445.038352 ± 0.002090, P 4.17003879 ± 3.5e-4 d; χ²ᵣ 1.41, scatter 30.28 min (median error 12.2 min). No flag.

No period stands out in the O − C.

![O − C of K2-282 b](figures/K2-282_b_oc.svg)

![K2-282 b folded, K2](figures/K2-282_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 220554210 c, K2-282 b subtracted; 41,430 points over 785.108 d, white noise 7470 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.5281 d | 2842 | 8.64 | 7.211 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 35.74104 d | 2842 | 8.64 | 7.211 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 34.11645 d | 2842 | 8.64 | 7.211 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 32.63313 d | 2842 | 8.64 | 7.211 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 31.27341 d | 2842 | 8.64 | 7.211 | 2 | alias (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 220554210 c, K2-282 b subtracted; 3,164 points over 78.09 d, white noise 214.1 ppm; periods 0.5 to 39.045 d; the periodogram's noise floor is SNR 5.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.84897 d | 3537 | 4.28 | 21.83 | 1 |  (1 transit with data) |
| 38.05787 d | 3670 | 4.36 | 21.05 | 1 | alias (1 transit with data) |
| 35.13507 d | 3194 | 3.3 | 20.28 | 1 | alias (1 transit with data) |
| 29.47583 d | 2253 | 3.3 | 17.55 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 2, -10.5σ; another planet's transit or a gap's edge?)) |
| 21.41711 d | 2409 | 1.29 | 16.38 | 1 | threshold (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

