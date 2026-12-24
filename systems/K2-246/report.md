# K2-246

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56721373 | 2 | 2 min | 26,186 | 2459554 to 2460799 |
| K2 | ktwo201386739 | 1 | 29 min | 2,352 | 2457583 to 2457652 |

## K2-246 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 10 | 8.91 | 0.03883 +0.00081 −0.00079 | 89.62 +0.27 −0.38 | 0.087 +0.084 −0.062 | 12.91 +0.30 −0.28 | 3.526 +0.074 −0.075 | 1507 +64 −60 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 0.2 yr; T0 2457624.055485 ± 0.004510, P 5.76972435 ± 1.3e-3 d; χ²ᵣ 7.496, scatter 39.24 min (median error 8.91 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-246 b](figures/K2-246_b_oc.svg)

![K2-246 b folded, K2](figures/K2-246_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-246 b subtracted; 26,051 points over 1245.18 d, white noise 12940 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.374595 d | 3122 | 1.09 | 6.237 | 27 | candidate |
| 4.510203 d | 4474 | 1.6 | 6.145 | 8 | candidate |
| 2.190733 d | 4156 | 0.916 | 6.089 | 17 | candidate |
| 2.746072 d | 4002 | 1.14 | 6.036 | 14 | candidate |
| 1.74431 d | 4498 | 0.586 | 5.942 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-246 b subtracted; 2,274 points over 69.0389 d, white noise 323.5 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 4.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.78116 d | 6740 | 2.27 | 18.48 | 1 | threshold (1 transit with data) |
| 23.36128 d | 7123 | 1.85 | 18.43 | 1 |  (1 transit with data) |
| 23.60418 d | 7112 | 1.86 | 18.43 | 1 |  (1 transit with data) |
| 27.02031 d | 6999 | 1.94 | 18.27 | 1 | alias (1 transit with data) |
| 23.13781 d | 6808 | 2.59 | 18.09 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
