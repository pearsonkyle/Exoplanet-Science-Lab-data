# K2-414

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301288279 | 2 | 10 min, 2 min | 17,573 | 2459448 to 2460828 |
| K2 | ktwo246220667 | 2 | 29 min | 3,741 | 2457738 to 2458384 |

## K2-414 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| K2 | 19 | not recovered (fold SNR 6.34) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.34; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-414 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4) | — | — | — | — | — | — | — | not run |
| K2 | 13 | 13 | 5.87 | 0.03395 +0.00124 −0.00095 | 89.11 +0.64 −0.88 | 0.291 +0.227 −0.206 | 18.62 +0.94 −1.85 | 2.705 +0.073 −0.067 | 1152 +86 −64 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 1.8 yr; T0 2457833.631480 ± 0.001660, P 6.66960310 ± 6.0e-5 d; χ²ᵣ 2.741, scatter 10.31 min (median error 5.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): 104100 ± 54200 ms/yr (ΔBIC -7.546).

![O − C of K2-414 c](figures/K2-414_c_oc.svg)

![K2-414 c folded, K2](figures/K2-414_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-414 b, K2-414 c subtracted; 17,482 points over 1380.39 d, white noise 5914 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 5.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.89398 d | 11830 | 1.35 | 10.24 | 2 | untested (single event: one transit carries 85% of the SNR²) |
| 28.6484 d | 11830 | 1.35 | 10.24 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 27.50246 d | 11830 | 1.35 | 10.24 | 2 | untested (single event: one transit carries 85% of the SNR²) |
| 29.25797 d | 11610 | 1.48 | 10.21 | 2 | untested (single event: one transit carries 85% of the SNR²; odd/even depths differ by 3.9σ (6113 and 13951 ppm): an eclipsing binary at 58.5159 d?) |
| 28.06376 d | 11600 | 1.48 | 10.21 | 2 | untested (single event: one transit carries 85% of the SNR²; odd/even depths differ by 3.9σ (6113 and 13952 ppm): an eclipsing binary at 56.1275 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-414 b, K2-414 c subtracted; 3,674 points over 645.803 d, white noise 227.5 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 6.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.40255 d | 2581 | 7.67 | 22.74 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 12, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 9.2σ (3555 and 1487 ppm): an eclipsing binary at 98.8051 d?) |
| 53.26397 d | 2560 | 3.32 | 21.77 | 2 | untested (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 1, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 7.1σ (1724 and 3393 ppm): an eclipsing binary at 106.5279 d?) |
| 52.679 d | 2545 | 3.32 | 18.59 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 12, -7.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.012, 44% of the transit's depth (SNR 10.5): a companion that bright is a star (eclipsing binary)) |
| 45.86283 d | 1819 | 3.92 | 18.28 | 3 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 77.2; odd/even depths differ by 10.7σ; odd/even depths differ by 9.8σ (299 and 2506 ppm): an eclipsing binary at 91.7257 d?) |
| 39.04994 d | 3718 | 2.23 | 18.09 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

