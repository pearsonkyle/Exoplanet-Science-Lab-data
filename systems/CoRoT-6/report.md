# CoRoT-6

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130502317 | 1 | 2 min | 11,993 | 2460480 to 2460506 |

## CoRoT-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 4.25 | 0.11318 +0.00613 −0.00593 | 89.28 +0.51 −0.62 | 0.207 +0.178 −0.146 | 16.46 +0.63 −0.58 | 4.476 +0.190 −0.236 | 12809 +1424 −1307 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (22 velocities: SOPHIE · Fridlund 2010, 14; HARPS03 · DRS 3.3.6, 8; left out as too coarse for this planet: Gaia RVS): K 296.60 +21.90 −24.00 m/s, mass 3.0950 +0.2710 −0.2680 M Jup (983.8 M⊕), e 0.042 +0.046 −0.029 (consistent with zero: under 0.13 at 95%). The catalogue: K 280 m/s, 2.96 M Jup, e 0.1.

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

