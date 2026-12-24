# K2-163

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo201427874 | 1 | 29 min | 2,340 | 2457583 to 2457652 |

## K2-163 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 9 | folded (SNR 13) | — | 0.03503 +0.00144 −0.00156 | 89.76 +0.17 −0.26 | 0.074 +0.082 −0.051 | 17.62 +0.34 −0.31 | 2.981 +0.053 −0.060 | 1227 +103 −107 | ok, 6 windows |

K2: too shallow to time transit by transit; all 11 transits folded at one period: T0 2457616.20492 ± 0.00228, P 6.6738165 ± 0.000762 d, 1320 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-163 b folded, K2](figures/K2-163_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-163 b subtracted; 2,259 points over 69.0389 d, white noise 239.9 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 13.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.80243 d | 20640 | 0.925 | 51.08 | 0 | threshold (0 transits with data) |
| 25.59811 d | 20590 | 0.898 | 51.08 | 0 | alias (0 transits with data) |
| 11.55228 d | 21060 | 0.907 | 51.06 | 0 | alias (0 transits with data) |
| 5.858745 d | 24150 | 0.613 | 51.05 | 0 | alias (0 transits with data) |
| 11.71722 d | 25340 | 0.587 | 51.04 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
