# TOI-1227

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360156606 | 7 | 2 min | 118,280 | 2458599 to 2461099 |

## TOI-1227 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 8.98 | 0.15961 +0.01407 −0.00673 | 88.69 +0.11 −0.16 | 0.809 +0.051 −0.036 | 35.38 +1.72 −2.08 | 4.913 +0.179 −0.167 | 25474 +4690 −2102 | ok, 6 windows |

**All missions on one line:** 6 times over 6.7 yr; T0 2459739.311605 ± 0.008790, P 27.36170884 ± 2.6e-4 d; χ²ᵣ 13.26, scatter 25.26 min (median error 8.98 min). Flags: excess scatter.

![O − C of TOI-1227 b](figures/TOI-1227_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: ESPRESSO19 SINGLEHR42 · DRS 3.3.10, 43; left out as too coarse for this planet: ESPRESSO19 MULTIMR84 · DRS 3.3.10): the amplitude is not measured: K < 12320 m/s, mass < 39.32 M Jup (95%), e 0.759 +0.158 −0.194, ω 349.9 +24.0 −14.8°.

![TOI-1227 b folded, TESS](figures/TOI-1227_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1227 b subtracted; 117,840 points over 2500.54 d, white noise 18540 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.661008 d | 2232 | 9.21 | 12.87 | 105 | threshold |
| 3.314384 d | 2227 | 11.5 | 10.27 | 54 | alias (secondary eclipse at phase 0.507, 98% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 0.8326292 d | 1225 | 7.03 | 8.823 | 202 | alias (odd/even depths differ by 6.9σ; odd/even depths differ by 6.5σ (385 and 2204 ppm): an eclipsing binary at 1.6653 d?) |
| 4.971931 d | 2792 | 7.95 | 8.637 | 35 | alias |
| 8.284758 d | 2806 | 8.67 | 7.067 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

