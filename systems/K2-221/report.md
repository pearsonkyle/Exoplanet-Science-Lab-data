# K2-221

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257801011 | 3 | 2 min | 41,400 | 2459448 to 2460233 |
| K2 | ktwo220650439 | 1 | 29 min | 3,133 | 2457393 to 2457471 |

## K2-221 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| K2 | 32 | folded (SNR 9.48) | — | 0.01490 +0.00159 −0.00160 | 87.99 +1.47 −1.81 | 0.279 +0.251 −0.203 | 7.93 +0.34 −0.28 | 2.227 +0.134 −0.235 | 222 +50 −45 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 33 transits folded at one period: T0 2457431.34351 ± 0.00242, P 2.3986309 ± 0.000258 d, 304 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-221 b folded, K2](figures/K2-221_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-221 b subtracted; 41,244 points over 785.034 d, white noise 3095 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.140678 d | 1247 | 0.303 | 5.473 | 27 | candidate |
| 3.002345 d | 786.9 | 1.04 | 5.362 | 19 | candidate |
| 0.9728838 d | 713.4 | 0.395 | 5.278 | 59 | candidate |
| 2.674334 d | 1106 | 0.424 | 5.062 | 21 | candidate |
| 1.740323 d | 574.2 | 0.963 | 5.037 | 34 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-221 b subtracted; 2,981 points over 77.9471 d, white noise 136.4 ppm; periods 0.5 to 38.974 d; the periodogram's noise floor is SNR 8.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.83342 d | 7920 | 0.77 | 42.73 | 0 | threshold (0 transits with data) |
| 18.16689 d | 5316 | 1.33 | 36.45 | 1 | threshold (1 transit with data) |
| 32.66416 d | 7417 | 1.49 | 35.01 | 1 | alias (1 transit with data) |
| 23.10993 d | 7188 | 1.86 | 33.28 | 1 | alias (1 transit with data) |
| 24.05036 d | 7202 | 1.88 | 33.17 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

