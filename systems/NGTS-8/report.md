# NGTS-8

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 102068384 | 1 | 2 min | 16,226 | 2460803 to 2460828 |

## NGTS-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 2.6 | 0.11152 +0.00231 −0.00242 | 86.97 +0.87 −0.72 | 0.408 +0.078 −0.108 | 7.72 +0.31 −0.29 | 2.569 +0.049 −0.042 | 12436 +520 −533 | ok, 9 windows |

**All missions on one line:** 9 times over 0.1 yr; T0 2460817.262769 ± 0.000864, P 2.50013755 ± 2.9e-4 d; χ²ᵣ 2.015, scatter 3.5 min (median error 2.6 min). No flag.

![O − C of NGTS-8 b](figures/NGTS-8_b_oc.svg)

**Transits and velocities in one fit** (11 velocities: HARPS15 EGGS · DRS 3.3.6, 11; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 16110 m/s, mass < 104.3 M Jup (95%), e 0.120 +0.173 −0.080 (consistent with zero: under 0.638 at 95%). The catalogue: K 149.95 m/s, 0.93 M Jup, e 0.01.

![NGTS-8 b folded, TESS](figures/NGTS-8_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-8 b subtracted; 16,155 points over 25.1205 d, white noise 6217 ppm; periods 0.5 to 12.56 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.894353 d | 3178 | 0.717 | 5.547 | 7 | unstable |
| 0.5440328 d | 1341 | 0.453 | 4.574 | 42 | candidate |
| 1.514691 d | 2556 | 0.312 | 4.458 | 16 | candidate |
| 1.44818 d | 1927 | 0.57 | 4.399 | 15 | alias |
| 2.05464 d | 1505 | 1.18 | 4.244 | 11 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

