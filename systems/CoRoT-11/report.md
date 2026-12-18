# CoRoT-11

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 110178537 | 1 | 2 min | 11,952 | 2460480 to 2460506 |

## CoRoT-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 3.93 | 0.12490 +0.00412 −0.00413 | 83.03 +0.30 −0.30 | 0.839 +0.020 −0.021 | 6.90 +0.18 −0.16 | 2.508 +0.068 −0.062 | 15601 +1046 −1015 | ok, 5 windows |

**All missions on one line:** 5 times over 0.1 yr; T0 2460493.416038 ± 0.001220, P 2.99337458 ± 4.4e-4 d; χ²ᵣ 0.2159, scatter 1.438 min (median error 3.93 min). No flag.

![O − C of CoRoT-11 b](figures/CoRoT-11_b_oc.svg)

**Transits and velocities in one fit** (15 velocities: HARPS03 EGGS · DRS 3.3.6, 8; HARPS03 · DRS 3.3.6, 7; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 3575 m/s, mass < 23.87 M Jup (95%), e 0.269 +0.315 −0.205 (consistent with zero: under 0.712 at 95%). The catalogue: K 280 m/s, 2.33 M Jup, e 0.

![CoRoT-11 b folded, TESS](figures/CoRoT-11_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-11 b subtracted; 11,860 points over 26.4056 d, white noise 7607 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.325152 d | 3217 | 0.692 | 4.808 | 12 | candidate |
| 2.045992 d | 2151 | 1.61 | 4.173 | 9 | unstable |
| 2.574116 d | 1685 | 3.43 | 4.113 | 8 | alias (single event: one transit carries 59% of the SNR²) |
| 2.607627 d | 1526 | 4.39 | 4.105 | 7 | alias (single event: one transit carries 60% of the SNR²) |
| 1.554008 d | 2380 | 0.97 | 4.047 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

