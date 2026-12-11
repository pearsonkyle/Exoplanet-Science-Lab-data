# K2-219

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266014079 | 3 | 2 min | 41,573 | 2459448 to 2460233 |
| K2 | ktwo220592745 | 1 | 29 min | 3,234 | 2457392 to 2457471 |

## K2-219 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| K2 | 19 | not recovered (fold SNR 6.28) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.28; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-219 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 7.46) | — | 0.01386 +0.00227 −0.00181 | 87.04 +1.74 −1.06 | 0.683 +0.170 −0.388 | 12.75 +1.86 −1.46 | 2.873 +0.909 −0.634 | 192 +68 −47 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 11 transits folded at one period: T0 2457431.77293 ± 0.00608, P 6.6671304 ± 0.00181 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-219 c folded, K2](figures/K2-219_c_k2_fold.svg)

## K2-219 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 3 | 9.57 | 0.01973 +0.00067 −0.00075 | 89.27 +0.52 −0.69 | 0.202 +0.176 −0.143 | 15.74 +0.72 −0.81 | 5.341 +0.208 −0.188 | 389 +27 −29 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.2 yr; T0 2457449.152957 ± 0.005250, P 11.13319711 ± 5.1e-3 d; χ²ᵣ 1.514, scatter 12.68 min (median error 9.57 min). No flag.

![O − C of K2-219 d](figures/K2-219_d_oc.svg)

![K2-219 d folded, K2](figures/K2-219_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-219 b, K2-219 c, K2-219 d subtracted; 41,415 points over 785.108 d, white noise 2273 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.561518 d | 985.6 | 1.52 | 6.06 | 6 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 81, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (1807 and 597 ppm): an eclipsing binary at 19.1230 d?) |
| 3.308783 d | 319.7 | 3.22 | 5.524 | 21 | alias |
| 13.11948 d | 856.6 | 1.5 | 5.228 | 6 | candidate (single event: one transit carries 76% of the SNR²) |
| 13.46192 d | 1306 | 1.85 | 5.187 | 2 | alias (single event: one transit carries 94% of the SNR²) |
| 0.8271988 d | 170.1 | 2.95 | 5.129 | 71 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-219 b, K2-219 c, K2-219 d subtracted; 3,082 points over 77.6201 d, white noise 81.61 ppm; periods 0.5 to 38.81 d; the periodogram's noise floor is SNR 9.63. Listed: 16.53797 d (1620 ppm, SNR 37.62, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.35051 d | 3351 | 2.44 | 44.46 | 1 | threshold (1 transit with data) |
| 32.77356 d | 3329 | 2.7 | 44.26 | 1 | alias (1 transit with data) |
| 35.18987 d | 3277 | 3.56 | 44.19 | 1 | alias (1 transit with data) |
| 34.4907 d | 3326 | 2.75 | 44.19 | 1 | alias (1 transit with data; odd/even depths differ by 28.3σ (-5 and 3314 ppm): an eclipsing binary at 68.9814 d?) |
| 35.69367 d | 3304 | 2.78 | 44.15 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

