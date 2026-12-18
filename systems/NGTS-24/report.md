# NGTS-24

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 151920165 | 7 | 30 min, 10 min, 2 min | 71,649 | 2458544 to 2461099 |

## NGTS-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | 42 | 5.85 | 0.07385 +0.00111 −0.00114 | 82.70 +0.43 −0.40 | 0.827 +0.015 −0.019 | 6.51 +0.26 −0.23 | 2.815 +0.051 −0.048 | 5454 +165 −167 | ok, 42 windows |

**All missions on one line:** 42 times over 7.0 yr; T0 2460077.313363 ± 0.000607, P 3.46788027 ± 2.2e-6 d; χ²ᵣ 0.8648, scatter 5.631 min (median error 5.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): 77.9 ± 211 ms/yr (ΔBIC 3.601).

![O − C of NGTS-24 b](figures/NGTS-24_b_oc.svg)

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 2374 m/s, mass < 21.12 M Jup (95%), e held. The catalogue: K 62 m/s, 0.52 M Jup, e 0.

![NGTS-24 b folded, TESS](figures/NGTS-24_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-24 b subtracted; 71,327 points over 2554.55 d, white noise 4244 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.55468 d | 1141 | 6.05 | 6.209 | 5 | candidate |
| 31.50226 d | 1270 | 4.03 | 6.056 | 5 | candidate |
| 53.36062 d | 1290 | 6.65 | 5.94 | 3 | alias |
| 76.67156 d | 1596 | 4.01 | 5.844 | 3 | candidate |
| 26.65101 d | 1244 | 2.45 | 5.501 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

