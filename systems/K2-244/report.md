# K2-244

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56814628 | 2 | 2 min | 25,676 | 2459554 to 2460799 |
| K2 | ktwo201211526 | 1 | 29 min | 2,430 | 2457583 to 2457652 |

## K2-244 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 9.72 | 0.02559 +0.00086 −0.00087 | 89.46 +0.27 −0.18 | 0.313 +0.104 −0.157 | 33.32 +0.59 −0.61 | 4.713 +0.154 −0.164 | 655 +45 −44 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-244 b folded, K2](figures/K2-244_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-244 b subtracted; 25,537 points over 1244.81 d, white noise 2018 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.334078 d | 1015 | 0.259 | 6.452 | 28 | candidate |
| 3.347978 d | 773.2 | 0.996 | 6.248 | 12 | candidate |
| 3.877797 d | 460.1 | 3.68 | 6.215 | 9 | candidate |
| 9.744684 d | 575.9 | 3.92 | 5.999 | 5 | candidate |
| 10.19932 d | 674.3 | 3.44 | 5.834 | 4 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-244 b subtracted; 2,381 points over 69.0389 d, white noise 59.06 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.885675 d | 2250 | 0.325 | 22.02 | 0 | residue (0 transits with data) |
| 9.01148 d | 1633 | 0.345 | 21.51 | 0 |  (0 transits with data) |
| 16.48431 d | 1404 | 0.383 | 20.76 | 0 |  (0 transits with data) |
| 11.51805 d | 2095 | 0.487 | 20.66 | 0 |  (0 transits with data) |
| 17.62803 d | 1310 | 0.439 | 20.58 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

