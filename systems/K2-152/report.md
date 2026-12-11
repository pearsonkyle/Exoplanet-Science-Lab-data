# K2-152

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56754291 | 2 | 2 min | 25,691 | 2459554 to 2460799 |
| K2 | ktwo201128338 | 1 | 29 min | 2,354 | 2457583 to 2457652 |

## K2-152 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | folded (SNR 7.79) | — | 0.04667 +0.00330 −0.00353 | 89.51 +0.16 −0.10 | 0.520 +0.108 −0.164 | 60.46 +1.02 −1.00 | 3.745 +0.295 −0.275 | 2178 +319 −317 | ok, 2 windows |
| K2 | 2 | 2 | 18.8 | 0.04636 +0.00217 −0.00229 | 89.90 +0.07 −0.11 | 0.104 +0.114 −0.073 | 59.68 +1.05 −0.94 | 4.329 +0.082 −0.090 | 2149 +206 −207 | ok, 2 windows |

TESS: too shallow to time transit by transit; all 2 transits folded at one period: T0 2460188.44136 ± 0.00471, P 32.6552960 ± 0.000428 d, 2130 ppm in the fold.

**Timing:** 2 times: too few for a line.

![K2-152 b folded, TESS](figures/K2-152_b_tess_fold.svg)

![K2-152 b folded, K2](figures/K2-152_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-152 b subtracted; 25,553 points over 1244.7 d, white noise 3586 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.00635 d | 2678 | 0.575 | 5.97 | 5 | candidate |
| 0.8465145 d | 840.4 | 0.672 | 5.88 | 43 | candidate |
| 18.91832 d | 2461 | 1.05 | 5.878 | 3 | candidate |
| 0.614385 d | 1147 | 0.256 | 5.843 | 60 | candidate |
| 20.14129 d | 2502 | 0.957 | 5.707 | 3 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-152 b subtracted; 2,278 points over 69.0389 d, white noise 252.1 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.94017 d | 2643 | 0.803 | 6.768 | 0 |  (0 transits with data) |
| 13.73439 d | 2776 | 0.84 | 6.754 | 0 |  (0 transits with data) |
| 20.08028 d | 1971 | 0.878 | 6.719 | 0 |  (0 transits with data) |
| 15.6374 d | 1909 | 1.27 | 6.605 | 1 |  (1 transit with data) |
| 22.75386 d | 2436 | 0.994 | 6.605 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

