# K2-365

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo204750116 | 1 | 29 min | 2,272 | 2456895 to 2456968 |

## K2-365 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | folded (SNR 20.5) | — | 0.02249 +0.00059 −0.00065 | 89.35 +0.45 −0.52 | 0.274 +0.183 −0.185 | 24.11 +1.10 −1.80 | 7.390 +0.213 −0.152 | 506 +27 −29 | ok, 3 windows |

K2: too shallow to time transit by transit; all 3 transits folded at one period: T0 2456922.23615 ± 0.00714, P 23.7967802 ± 0.00905 d, 407 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-365 b folded, K2](figures/K2-365_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-365 b subtracted; 2,105 points over 65.0342 d, white noise 200.6 ppm; periods 0.5 to 28.516 d; the periodogram's noise floor is SNR 9.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.94452 d | 2790 | 0.785 | 30.69 | 0 |  (0 transits with data) |
| 22.41975 d | 2883 | 0.703 | 30.69 | 0 |  (0 transits with data) |
| 24.56845 d | 2765 | 0.87 | 30.69 | 0 |  (0 transits with data) |
| 23.82692 d | 2179 | 2.05 | 30.09 | 0 | residue (0 transits with data) |
| 27.42248 d | 2707 | 1.3 | 29.05 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

