# K2-149

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 429035886 | 3 | 2 min | 38,956 | 2459448 to 2460233 |
| K2 | ktwo220522664 | 1 | 29 min | 3,328 | 2457392 to 2457471 |

## K2-149 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 7.73) | — | 0.02681 +0.00212 −0.00216 | 89.22 +0.50 −0.41 | 0.438 +0.173 −0.269 | 31.83 +2.95 −2.79 | 2.480 +0.221 −0.179 | 719 +118 −111 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 7 transits folded at one period: T0 2457433.66813 ± 0.00334, P 11.3304467 ± 0.00167 d, 750 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-149 b folded, K2](figures/K2-149_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-149 b subtracted; 38,798 points over 785.283 d, white noise 5388 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.94491 d | 3388 | 1.61 | 6.031 | 3 | candidate |
| 5.235894 d | 1790 | 1.42 | 5.982 | 11 | candidate |
| 9.926369 d | 2622 | 1.62 | 5.713 | 4 | candidate |
| 8.362561 d | 2246 | 1.16 | 5.678 | 8 | candidate |
| 2.545337 d | 1001 | 1.97 | 5.42 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-149 b subtracted; 3,235 points over 78.519 d, white noise 289.8 ppm; periods 0.5 to 39.26 d; the periodogram's noise floor is SNR 3.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.32762 d | 3207 | 1.12 | 11.56 | 1 |  (1 transit with data) |
| 23.72585 d | 3235 | 0.957 | 10.7 | 0 |  (0 transits with data) |
| 22.28457 d | 3336 | 0.779 | 10.7 | 0 |  (0 transits with data) |
| 28.16951 d | 4257 | 0.555 | 10.7 | 0 |  (0 transits with data) |
| 18.00324 d | 1804 | 0.865 | 9.869 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

