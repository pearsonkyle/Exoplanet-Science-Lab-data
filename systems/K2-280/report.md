# K2-280

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 119605900 | 1 | 2 min | 15,168 | 2460804 to 2460828 |
| K2 | ktwo216494238 | 1 | 29 min | 3,191 | 2457302 to 2457383 |

## K2-280 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 8.53 | 0.04638 +0.00249 −0.00274 | 89.61 +0.27 −0.37 | 0.212 +0.190 −0.147 | 23.76 +1.20 −0.95 | 8.963 +0.385 −0.573 | 2151 +237 −247 | ok, 1 window |
| K2 | 3 | 3 | 2.87 | 0.05589 +0.00095 −0.00108 | 89.32 +0.32 −0.24 | 0.381 +0.104 −0.168 | 24.66 +1.35 −1.29 | 8.375 +0.111 −0.096 | 3124 +107 −120 | ok, 3 windows |

**All missions on one line:** 4 times over 9.6 yr; T0 2457486.638602 ± 0.001680, P 19.89558732 ± 5.2e-5 d; χ²ᵣ 2.25, scatter 5.117 min (median error 5.1 min). No flag.

![O − C of K2-280 b](figures/K2-280_b_oc.svg)

![K2-280 b folded, TESS](figures/K2-280_b_tess_fold.svg)

![K2-280 b folded, K2](figures/K2-280_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-280 b subtracted; 15,097 points over 24.7449 d, white noise 3171 ppm; periods 0.5 to 12.372 d; the periodogram's noise floor is SNR 2.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.836605 d | 1741 | 0.787 | 4.606 | 4 | candidate |
| 0.9694219 d | 1199 | 0.321 | 4.538 | 20 | candidate |
| 3.496748 d | 1268 | 0.951 | 4.517 | 6 | candidate |
| 0.5984807 d | 807.4 | 0.377 | 4.336 | 35 | candidate |
| 11.55296 d | 972.8 | 4.12 | 4.277 | 2 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-280 b subtracted; 3,048 points over 80.8485 d, white noise 112.8 ppm; periods 0.5 to 40.424 d; the periodogram's noise floor is SNR 26.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.08024 d | 21340 | 1.19 | 132.3 | 1 | alias (1 transit with data) |
| 35.9319 d | 20370 | 1.62 | 130 | 1 | alias (1 transit with data) |
| 20.36123 d | 22380 | 0.902 | 129.7 | 0 | residue (0 transits with data) |
| 24.40938 d | 23120 | 0.754 | 129.7 | 0 | alias (0 transits with data) |
| 29.33395 d | 21980 | 1.24 | 127.1 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

