# KIC 10525077

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010525077 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## KIC 10525077 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 11.4 | 0.04633 +0.00067 −0.00074 | 89.98 +0.02 −0.02 | 0.126 +0.123 −0.088 | 291.80 +3.98 −6.95 | 23.169 +0.280 −0.231 | 2147 +62 −68 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![KIC 10525077 b folded, Kepler](figures/KIC_10525077_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** KIC 10525077 b subtracted; 64,555 points over 1459.45 d, white noise 385.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.0071 d | 104 | 4.01 | 7.472 | 122 | threshold |
| 33.02012 d | 143.9 | 4.25 | 6.262 | 42 | alias |
| 22.01318 d | 109.4 | 4.78 | 6.001 | 60 | alias |
| 36.76663 d | 220.6 | 1.79 | 5.885 | 37 | candidate |
| 22.55622 d | 187.7 | 1.52 | 5.705 | 54 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

