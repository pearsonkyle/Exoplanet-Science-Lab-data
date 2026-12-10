# CoRoT-6

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130502317 | 1 | 2 min | 11,993 | 2460480 to 2460506 |

## CoRoT-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 4.25 | 0.11453 +0.00571 −0.00547 | 89.41 +0.40 −0.60 | 0.181 +0.184 −0.124 | 17.63 +0.51 −0.56 | 4.209 +0.155 −0.206 | 13117 +1341 −1223 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![CoRoT-6 b folded, TESS](figures/CoRoT-6_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-6 b subtracted; 11,901 points over 26.4056 d, white noise 11640 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.212242 d | 13960 | 0.21 | 5.294 | 4 | unstable (single event: one transit carries 60% of the SNR²) |
| 2.021017 d | 6292 | 0.485 | 5.165 | 8 | candidate |
| 1.123194 d | 4458 | 0.528 | 5.046 | 14 | candidate |
| 0.5615867 d | 3162 | 0.494 | 4.81 | 27 | candidate |
| 3.417825 d | 4890 | 1.1 | 4.78 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

