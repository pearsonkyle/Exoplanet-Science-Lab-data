# K2-77

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 435339847 | 6 | 2 min | 92,588 | 2458438 to 2460259 |
| K2 | ktwo210363145 | 1 | 29 min | 2,983 | 2457062 to 2457133 |

## K2-77 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | folded (SNR 11.8) | — | 0.03158 +0.00150 −0.00152 | 88.30 +0.26 −0.21 | 0.609 +0.056 −0.074 | 20.47 +0.76 −0.70 | 2.549 +0.118 −0.099 | 997 +97 −94 | ok, 17 windows |
| K2 | 9 | folded (SNR 8.08) | — | 0.02899 +0.00249 −0.00211 | 88.72 +0.75 −0.48 | 0.460 +0.167 −0.267 | 20.51 +0.71 −0.71 | 2.795 +0.262 −0.278 | 841 +150 −118 | ok, 5 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459350.42859 ± 0.00225, P 8.2001142 ± 0.000035 d, 932 ppm in the fold.

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2457095.40869 ± 0.00304, P 8.1995069 ± 0.00122 d, 740 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-77 b folded, TESS](figures/K2-77_b_tess_fold.svg)

![K2-77 b folded, K2](figures/K2-77_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-77 b subtracted; 92,263 points over 1821 d, white noise 2075 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 27.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.49478 d | 5317 | 1.95 | 16.57 | 2 | threshold (single event: one transit carries 72% of the SNR²) |
| 89.43071 d | 3497 | 1.95 | 14.57 | 3 | untested (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, -6.4σ; another planet's transit or a gap's edge?)) |
| 59.62047 d | 3497 | 1.95 | 14.57 | 3 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, -6.4σ; another planet's transit or a gap's edge?)) |
| 44.71535 d | 3497 | 1.95 | 14.57 | 3 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, -6.4σ; another planet's transit or a gap's edge?)) |
| 71.54456 d | 3482 | 1.95 | 14.55 | 3 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.3σ (5102 and 1018 ppm): an eclipsing binary at 143.0891 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-77 b subtracted; 2,873 points over 70.5507 d, white noise 125.2 ppm; periods 0.5 to 35.275 d; the periodogram's noise floor is SNR 8.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.99824 d | 11660 | 0.646 | 36.47 | 0 | alias (0 transits with data) |
| 18.88489 d | 11180 | 0.719 | 36.45 | 0 | alias (0 transits with data) |
| 21.3274 d | 7784 | 1.24 | 32.26 | 1 | alias (1 transit with data) |
| 21.08764 d | 7580 | 1.23 | 31.56 | 1 | alias (1 transit with data) |
| 25.25806 d | 9100 | 2 | 31.03 | 1 | threshold (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

