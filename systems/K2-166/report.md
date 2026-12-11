# K2-166

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377171980 | 2 | 2 min | 26,417 | 2459553 to 2460799 |
| K2 | ktwo201615463 | 1 | 29 min | 2,370 | 2457583 to 2457652 |

## EPIC 201615463 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.08) | — | — | — | — | — | — | — | not run |
| K2 | 14 | folded (SNR 7.72) | — | 0.01192 +0.00127 −0.00096 | 86.68 +2.06 −2.51 | 0.378 +0.290 −0.235 | 6.52 +0.17 −0.17 | 4.201 +0.277 −0.797 | 142 +32 −22 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.08; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 19 transits folded at one period: T0 2457617.39475 ± 0.00356, P 3.7995007 ± 0.000679 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

![EPIC 201615463 c folded, K2](figures/EPIC_201615463_c_k2_fold.svg)

## K2-166 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| K2 | 6 | folded (SNR 7.88) | — | 0.01466 +0.00101 −0.00095 | 88.12 +1.10 −0.89 | 0.369 +0.166 −0.217 | 11.16 +0.30 −0.30 | 5.486 +0.331 −0.425 | 215 +31 −27 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 8 transits folded at one period: T0 2457620.89257 ± 0.00613, P 8.5114034 ± 0.00263 d, 205 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-166 b folded, K2](figures/K2-166_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201615463 c, K2-166 b subtracted; 26,281 points over 1245.44 d, white noise 2478 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.63119 d | 618.3 | 9.38 | 6.538 | 4 | alias (single event: one transit carries 87% of the SNR²; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1036 and 338 ppm): an eclipsing binary at 23.2624 d?) |
| 9.530878 d | 531.8 | 8.08 | 6.416 | 6 | alias (single event: one transit carries 72% of the SNR²) |
| 6.393379 d | 668.8 | 3.54 | 6.408 | 7 | residue |
| 3.196637 d | 413 | 4.22 | 6.081 | 13 | alias (single event: one transit carries 52% of the SNR²) |
| 5.718518 d | 471.6 | 5.11 | 5.681 | 7 | alias (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201615463 c, K2-166 b subtracted; 2,293 points over 68.8346 d, white noise 94.03 ppm; periods 0.5 to 28.567 d; the periodogram's noise floor is SNR 5.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.67511 d | 1337 | 2.93 | 18.71 | 1 |  (1 transit with data) |
| 22.32483 d | 1345 | 2.92 | 18.34 | 1 |  (1 transit with data) |
| 23.16463 d | 1312 | 2.95 | 18.31 | 1 |  (1 transit with data) |
| 24.89125 d | 1332 | 3.02 | 18.26 | 1 |  (1 transit with data) |
| 21.21154 d | 1274 | 3.38 | 18.08 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

