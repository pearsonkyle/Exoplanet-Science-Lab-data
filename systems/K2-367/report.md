# K2-367

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo206055981 | 1 | 29 min | 3,041 | 2456977 to 2457046 |

## K2-367 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | 3 | 10.6 | 0.03212 +0.00150 −0.00146 | 89.64 +0.26 −0.36 | 0.270 +0.220 −0.195 | 42.38 +2.63 −3.75 | 3.669 +0.151 −0.157 | 1032 +99 −92 | ok, 3 windows |

**All missions on one line:** 3 times over 0.1 yr; T0 2457038.645458 ± 0.015000, P 20.63645293 ± 1.8e-2 d; χ²ᵣ 15.03, scatter 25.46 min (median error 10.6 min). No flag.

![O − C of K2-367 b](figures/K2-367_b_oc.svg)

![K2-367 b folded, K2](figures/K2-367_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-367 b subtracted; 2,967 points over 69.0797 d, white noise 172.8 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 7.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6539354 d | 14140 | 0.16 | 22.75 | 0 | threshold (0 transits with data) |
| 0.9399069 d | 43750000000 | 0.306 | 20.89 | 0 | threshold (0 transits with data) |
| 0.8786419 d | 222600000000 | 0.3 | 20.89 | 0 | threshold (0 transits with data) |
| 0.9603612 d | 38030000000 | 0.309 | 20.89 | 0 | threshold (0 transits with data) |
| 0.8582181 d | 114300000000 | 0.297 | 20.89 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

