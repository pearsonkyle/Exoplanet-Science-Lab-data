# NGTS-31

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 167714124 | 5 | 30 min, 10 min, 2 min | 38,626 | 2458438 to 2461046 |

## NGTS-31 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | 32 | 2.99 | 0.10556 +0.00138 −0.00122 | 88.43 +0.95 −0.94 | 0.275 +0.141 −0.163 | 10.02 +0.32 −0.54 | 3.409 +0.042 −0.036 | 11142 +293 −257 | ok, 32 windows |

**All missions on one line:** 32 times over 7.1 yr; T0 2460017.402712 ± 0.000340, P 4.16273084 ± 1.3e-6 d; χ²ᵣ 0.7832, scatter 2.941 min (median error 2.99 min). No flag.

No period stands out in the O − C.

Period change (not significant): 21.86 ± 168 ms/yr (ΔBIC 3.449).

![O − C of NGTS-31 b](figures/NGTS-31_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 6508 m/s, mass < 53.82 M Jup (95%), e held. The catalogue: K 146.63 m/s, 1.12 M Jup, e 0.

![NGTS-31 b folded, TESS](figures/NGTS-31_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-31 b subtracted; 38,374 points over 2607.84 d, white noise 2760 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.984274 d | 679.4 | 1.56 | 5.688 | 67 | candidate |
| 0.9284571 d | 237.6 | 5.7 | 5.682 | 150 | alias |
| 5.845939 d | 984.5 | 2.05 | 5.602 | 24 | candidate |
| 3.05036 d | 956 | 1.14 | 5.601 | 31 | unstable |
| 2.961383 d | 890.3 | 1.23 | 5.534 | 39 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

