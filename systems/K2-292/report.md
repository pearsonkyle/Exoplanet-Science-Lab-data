# K2-292

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212628254 | 1 | 29 min | 2,924 | 2458180 to 2458247 |

## K2-292 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 4 | 4 | 2.54 | 0.02420 +0.00037 −0.00035 | 88.29 +0.10 −0.10 | 0.731 +0.022 −0.024 | 25.53 +0.71 −0.75 | 3.506 +0.069 −0.060 | 586 +18 −17 | ok, 4 windows |

**All missions on one line:** 4 times over 0.1 yr; T0 2458214.248422 ± 0.001830, P 16.98339379 ± 1.7e-3 d; χ²ᵣ 3.758, scatter 3.549 min (median error 2.54 min). No flag.

![O − C of K2-292 b](figures/K2-292_b_oc.svg)

![K2-292 b folded, K2](figures/K2-292_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-292 b subtracted; 2,856 points over 66.9467 d, white noise 41.99 ppm; periods 0.5 to 33.473 d; the periodogram's noise floor is SNR 4.75. Listed: 7.665599 d (132.2 ppm, SNR 12.04, 9 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.07611 d | 625.4 | 2.84 | 17.9 | 1 |  (1 transit with data; odd/even depths differ by 11.5σ (25 and 608 ppm): an eclipsing binary at 58.1522 d?) |
| 31.56115 d | 476.2 | 3.4 | 17.31 | 1 |  (1 transit with data; odd/even depths differ by 8.9σ (69 and 579 ppm): an eclipsing binary at 63.1223 d?) |
| 27.11092 d | 687.2 | 1.75 | 15.98 | 1 |  (1 transit with data) |
| 32.50393 d | 667.6 | 1.86 | 15.84 | 1 |  (1 transit with data) |
| 33.46504 d | 374.5 | 3.46 | 13.85 | 1 |  (1 transit with data; odd/even depths differ by 7.9σ (36 and 385 ppm): an eclipsing binary at 66.9301 d?) |

![Periodogram, K2](figures/residual_k2.svg)

