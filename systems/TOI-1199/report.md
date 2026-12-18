# TOI-1199

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 99869022 | 5 | 30 min, 2 min | 45,757 | 2458683 to 2460367 |

## TOI-1199 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 26 | 2.02 | 0.06764 +0.00080 −0.00074 | 83.30 +0.32 −0.31 | 0.838 +0.013 −0.015 | 7.38 +0.23 −0.23 | 2.473 +0.030 −0.030 | 4575 +109 −99 | ok, 26 windows |

**All missions on one line:** 26 times over 4.6 yr; T0 2459453.581330 ± 0.000283, P 3.67146580 ± 2.2e-6 d; χ²ᵣ 0.7578, scatter 1.818 min (median error 2.02 min). No flag.

No period stands out in the O − C.

Period change (not significant): 231 ± 227 ms/yr (ΔBIC 2.226).

![O − C of TOI-1199 b](figures/TOI-1199_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 334.5 m/s, mass < 2.95 M Jup (95%), e held. The catalogue: K 27.5 m/s, 0.239 M Jup, e 0.03.

![TOI-1199 b folded, TESS](figures/TOI-1199_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1199 b subtracted; 45,536 points over 1684.06 d, white noise 1221 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.36367 d | 1450 | 1.03 | 7.975 | 1 |  (1 transit with data) |
| 78.77494 d | 1449 | 1.03 | 7.971 | 1 |  (1 transit with data) |
| 75.19426 d | 1450 | 1.03 | 7.962 | 1 |  (1 transit with data) |
| 68.92807 d | 1450 | 1.03 | 7.962 | 1 |  (1 transit with data) |
| 55.14246 d | 1450 | 1.03 | 7.962 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

