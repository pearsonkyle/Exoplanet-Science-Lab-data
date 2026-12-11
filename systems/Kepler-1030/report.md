# Kepler-1030

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009347009 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1030 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 67 | folded (SNR 26.3) | — | 0.02572 +0.00069 −0.00067 | 89.58 +0.26 −0.23 | 0.277 +0.133 −0.166 | 37.44 +1.33 −1.66 | 3.877 +0.094 −0.084 | 662 +36 −34 | ok, 64 windows |

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455700.78972 ± 0.00303, P 19.3294512 ± 0.000139 d, 699 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1030 b folded, Kepler](figures/Kepler-1030_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1030 b subtracted; 64,574 points over 1459.45 d, white noise 511.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.22645 d | 189 | 1.75 | 6.978 | 126 | alias (one transit deviates (epoch 30, 4.7σ; another planet's transit or a gap's edge?)) |
| 27.50517 d | 275.6 | 2.07 | 6.751 | 47 | candidate |
| 24.19581 d | 226.4 | 2.54 | 6.61 | 54 | candidate |
| 11.93346 d | 278.6 | 0.785 | 6.274 | 0 |  (0 transits with data) |
| 6.978177 d | 142.8 | 1.42 | 5.84 | 174 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

