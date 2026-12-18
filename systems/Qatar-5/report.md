# Qatar-5

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 190998418 | 3 | 2 min | 47,084 | 2458765 to 2460610 |

## Qatar-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 1.57 | 0.10258 +0.00117 −0.00135 | 87.17 +0.79 −0.54 | 0.398 +0.062 −0.100 | 8.07 +0.29 −0.24 | 2.812 +0.023 −0.022 | 10522 +242 −276 | ok, 22 windows |

**All missions on one line:** 22 times over 5.0 yr; T0 2459804.316131 ± 0.000247, P 2.87929324 ± 1.0e-6 d; χ²ᵣ 1.15, scatter 1.639 min (median error 1.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): -25.09 ± 115 ms/yr (ΔBIC 3.036).

![O − C of Qatar-5 b](figures/Qatar-5_b_oc.svg)

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 2432 m/s, mass < 18.26 M Jup (95%), e held. The catalogue: K 568 m/s, 4.32 M Jup, e 0.

**Long baseline:** 28 times over 7.82 yr (literature 6, TESS 22): dP/dt 23.67 ± 66.7 ms/yr (ΔBIC 3.206). No flag; Q′★ above 1.7e+3 (95%) if the planet raises the tide.

![All published times of Qatar-5 b](figures/Qatar-5_b_baseline.svg)

![Qatar-5 b folded, TESS](figures/Qatar-5_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-5 b subtracted; 46,862 points over 1845.61 d, white noise 3197 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.654246 d | 924.1 | 1.44 | 5.741 | 12 | candidate |
| 5.432175 d | 1234 | 0.682 | 5.556 | 13 | candidate |
| 1.666427 d | 758.5 | 0.529 | 5.39 | 42 | unstable |
| 2.112736 d | 561.1 | 1.19 | 5.214 | 32 | unstable |
| 1.357016 d | 405.6 | 1.51 | 5.161 | 48 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

