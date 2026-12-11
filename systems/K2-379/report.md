# K2-379

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 90090343 | 1 | 2 min | 14,761 | 2460803 to 2460828 |
| K2 | ktwo214173069 | 1 | 29 min | 3,158 | 2457302 to 2457383 |

## K2-379 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 5 | 6.66 | 0.02669 +0.00156 −0.00130 | 88.87 +0.69 −0.69 | 0.466 +0.190 −0.268 | 23.59 +2.28 −3.13 | 2.594 +0.139 −0.123 | 713 +86 −68 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457339.017228 ± 0.001970, P 8.77780633 ± 8.4e-4 d; χ²ᵣ 0.3289, scatter 3.256 min (median error 6.66 min). No flag.

![O − C of K2-379 b](figures/K2-379_b_oc.svg)

![K2-379 b folded, K2](figures/K2-379_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-379 b subtracted; 14,691 points over 25.0572 d, white noise 4371 ppm; periods 0.5 to 12.529 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.006997 d | 2646 | 0.375 | 5.406 | 9 | candidate |
| 5.132404 d | 2008 | 0.976 | 4.93 | 5 | candidate |
| 5.566767 d | 2729 | 0.638 | 4.846 | 4 | candidate |
| 1.302872 d | 1787 | 0.362 | 4.789 | 16 | candidate |
| 2.202643 d | 1404 | 0.935 | 4.768 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-379 b subtracted; 2,994 points over 80.7871 d, white noise 154.4 ppm; periods 0.5 to 39.293 d; the periodogram's noise floor is SNR 14.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.07402 d | 12550 | 0.868 | 59.93 | 0 | alias (0 transits with data) |
| 19.24998 d | 12720 | 0.797 | 59.93 | 0 | alias (0 transits with data) |
| 20.34834 d | 12700 | 0.98 | 59.86 | 0 | alias (0 transits with data) |
| 23.18446 d | 12360 | 1.02 | 59.63 | 0 | alias (0 transits with data) |
| 16.31198 d | 12430 | 1.08 | 58.98 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

