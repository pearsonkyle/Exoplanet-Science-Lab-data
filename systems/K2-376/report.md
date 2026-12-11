# K2-376

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 117414377 | 6 | 2 min, 3 min | 81,738 | 2458870 to 2461063 |
| K2 | ktwo212222383 | 1 | 29 min | 3,513 | 2458095 to 2458175 |

## K2-376 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 5.81) | — | — | — | — | — | — | — | not run |
| K2 | 14 | folded (SNR 15.7) | — | 0.00951 +0.00193 −0.00149 | 86.64 +2.08 −1.33 | 0.704 +0.177 −0.441 | 11.40 +1.52 −1.60 | 2.739 +1.118 −0.751 | 91 +40 −26 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.81; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2458137.17656 ± 0.0016, P 5.7770712 ± 0.000403 d, 159 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-376 b folded, K2](figures/K2-376_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-376 b subtracted; 81,420 points over 2192.5 d, white noise 1067 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 7.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.14611 d | 950.1 | 1.66 | 7.688 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 84.59868 d | 936.1 | 1.69 | 7.657 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 76.13882 d | 930.1 | 1.69 | 7.606 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 14.23181 d | 159.9 | 9.45 | 6.359 | 8 | alias |
| 35.25841 d | 396.2 | 2.78 | 6.356 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-376 b subtracted; 3,446 points over 79.4734 d, white noise 49.91 ppm; periods 0.5 to 39.737 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.09467 d | 131.1 | 2.48 | 7.015 | 3 | candidate |
| 30.54175 d | 174.3 | 1.83 | 6.032 | 1 |  (1 transit with data) |
| 16.04726 d | 97.59 | 2.54 | 6.01 | 4 | alias (odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (9 and 130 ppm): an eclipsing binary at 32.0945 d?) |
| 6.417235 d | 55.12 | 2.46 | 5.836 | 12 | alias |
| 8.791674 d | 74.47 | 1.21 | 5.393 | 5 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

