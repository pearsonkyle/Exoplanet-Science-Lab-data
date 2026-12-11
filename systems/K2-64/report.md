# K2-64

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38129680 | 2 | 2 min | 25,497 | 2459448 to 2460828 |
| K2 | ktwo206125618 | 1 | 29 min | 2,995 | 2456978 to 2457046 |

## K2-64 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 11.5) | — | 0.02560 +0.00116 −0.00107 | 89.43 +0.40 −0.62 | 0.155 +0.157 −0.110 | 15.16 +0.66 −0.59 | 3.319 +0.100 −0.128 | 656 +61 −54 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 11 transits folded at one period: T0 2457012.29648 ± 0.0027, P 6.5348429 ± 0.000893 d, 676 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-64 b folded, K2](figures/K2-64_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-64 b subtracted; 25,381 points over 1380.42 d, white noise 9361 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.393153 d | 3537 | 0.765 | 6.146 | 15 | candidate |
| 3.675172 d | 4471 | 0.74 | 6.061 | 10 | candidate |
| 5.856064 d | 4295 | 1.02 | 5.868 | 7 | candidate |
| 3.361052 d | 5277 | 0.433 | 5.846 | 11 | candidate |
| 0.7224394 d | 2889 | 0.304 | 5.773 | 50 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-64 b subtracted; 2,909 points over 68.4257 d, white noise 241.2 ppm; periods 0.5 to 34.213 d; the periodogram's noise floor is SNR 5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.93528 d | 4178 | 0.792 | 18.96 | 0 |  (0 transits with data) |
| 24.81492 d | 5121 | 0.881 | 17.12 | 0 |  (0 transits with data) |
| 26.74776 d | 4871 | 1.29 | 16.46 | 0 |  (0 transits with data) |
| 25.33849 d | 2808 | 3.47 | 16.12 | 1 | threshold (1 transit with data) |
| 5.291111 d | 3568 | 0.367 | 15.34 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

