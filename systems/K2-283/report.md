# K2-283

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266017624 | 2 | 2 min | 27,808 | 2459448 to 2460233 |
| K2 | ktwo220629489 | 1 | 29 min | 3,311 | 2457392 to 2457471 |

## K2-283 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 6.18) | — | — | — | — | — | — | — | not run |
| K2 | 39 | 35 | 4.58 | 0.04106 +0.00081 −0.00082 | 86.18 +0.38 −0.35 | 0.508 +0.041 −0.045 | 7.63 +0.13 −0.12 | 1.754 +0.038 −0.037 | 1686 +67 −67 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 35 times over 0.2 yr; T0 2457431.408421 ± 0.000538, P 1.92112826 ± 4.7e-5 d; χ²ᵣ 1.261, scatter 5.715 min (median error 4.58 min). No flag.

No period stands out in the O − C.

![O − C of K2-283 b](figures/K2-283_b_oc.svg)

![K2-283 b folded, K2](figures/K2-283_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-283 b subtracted; 27,694 points over 785.108 d, white noise 10490 ppm; periods 0.5 to 28.188 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9903722 d | 2711 | 0.51 | 5.588 | 38 | candidate |
| 1.315209 d | 2254 | 0.947 | 5.395 | 29 | candidate |
| 1.129612 d | 2699 | 0.54 | 5.306 | 33 | candidate |
| 0.6554097 d | 1724 | 0.739 | 5.284 | 59 | alias |
| 1.478908 d | 2592 | 0.73 | 5.26 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-283 b subtracted; 3,211 points over 78.1717 d, white noise 261.3 ppm; periods 0.5 to 39.086 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.78912 d | 5227 | 1.19 | 18.53 | 0 |  (0 transits with data) |
| 27.30407 d | 2749 | 2.76 | 17.75 | 1 |  (1 transit with data) |
| 0.65377 d | 77310 | 0.219 | 17.62 | 0 |  (0 transits with data) |
| 0.6333115 d | 12400 | 0.181 | 17.56 | 0 |  (0 transits with data) |
| 0.8378122 d | 93510 | 0.141 | 17.55 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

