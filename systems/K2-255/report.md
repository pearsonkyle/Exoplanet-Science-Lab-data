# K2-255

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo228894622 | 1 | 29 min | 2,409 | 2457583 to 2457652 |

## K2-255 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 28 | 27 | 3.38 | 0.04035 +0.00080 −0.00086 | 86.24 +0.33 −0.31 | 0.560 +0.038 −0.044 | 8.54 +0.16 −0.17 | 1.546 +0.036 −0.033 | 1628 +65 −69 | ok, 27 windows |

**All missions on one line:** 27 times over 0.2 yr; T0 2457622.584915 ± 0.000562, P 1.96405794 ± 5.1e-5 d; χ²ᵣ 2.353, scatter 4.652 min (median error 3.38 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-255 b](figures/K2-255_b_oc.svg)

![K2-255 b folded, K2](figures/K2-255_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-255 b subtracted; 2,350 points over 69.0389 d, white noise 202.2 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.71899 d | 5655 | 0.879 | 22.17 | 0 | alias (0 transits with data) |
| 28.51038 d | 5701 | 0.842 | 22.17 | 0 |  (0 transits with data) |
| 23.59605 d | 5602 | 0.93 | 22.17 | 0 |  (0 transits with data) |
| 25.54019 d | 5522 | 1.04 | 22.09 | 0 |  (0 transits with data) |
| 23.32569 d | 5399 | 1.4 | 21.51 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

