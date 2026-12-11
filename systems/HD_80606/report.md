# HD 80606

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 457134360 | 2 | 2 min | 35,159 | 2458870 to 2459607 |

## HD 80606 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 3.63 | 0.10120 +0.00158 −0.00170 | 89.22 +0.04 −0.03 | 0.831 +0.014 −0.016 | 93.57 +2.85 −2.59 | 11.819 +0.183 −0.202 | 10241 +323 −341 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HD 80606 b folded, TESS](figures/HD_80606_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 80606 b subtracted; 35,040 points over 736.464 d, white noise 2191 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.29466 d | 1202 | 5.56 | 8.596 | 3 | candidate |
| 15.77747 d | 898.3 | 6.55 | 8.011 | 4 | alias |
| 37.3661 d | 1293 | 5.56 | 7.801 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 35.4978 d | 1293 | 5.56 | 7.801 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 33.80742 d | 1293 | 5.56 | 7.801 | 2 | alias (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

