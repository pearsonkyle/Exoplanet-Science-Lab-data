# TIC 52059926

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 52059926 | 8 | 30 min, 10 min, 2 min | 68,419 | 2458325 to 2460933 |

## TIC 52059926 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 2.12 | 0.14043 +0.00329 −0.00417 | 89.66 +0.07 −0.06 | 0.489 +0.073 −0.084 | 166.50 +6.23 −6.40 | 4.807 +0.100 −0.096 | 19720 +936 −1153 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 4447 m/s, mass < 91.61 M Jup (95%), e held. The catalogue: K 862 m/s, 16.9 M Jup, e 0.51.

![TIC 52059926 b folded, TESS](figures/TIC_52059926_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 52059926 b subtracted; 68,024 points over 2607.85 d, white noise 2383 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.462 d | 2433 | 1.68 | 6.105 | 4 | unstable |
| 16.00718 d | 1522 | 1.31 | 6.102 | 11 | candidate |
| 98.62699 d | 3290 | 1.3 | 5.994 | 3 | unstable |
| 57.96425 d | 3877 | 0.938 | 5.942 | 2 | alias |
| 87.0465 d | 2839 | 1.42 | 5.805 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

