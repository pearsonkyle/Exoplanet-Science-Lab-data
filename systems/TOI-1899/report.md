# TOI-1899

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 172370679 | 8 | 2 min | 136,561 | 2458683 to 2460559 |

## TOI-1899 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 1.52 | 0.17295 +0.00271 −0.00319 | 89.63 +0.13 −0.09 | 0.370 +0.076 −0.118 | 54.77 +1.90 −1.62 | 4.674 +0.050 −0.053 | 29912 +946 −1092 | ok, 7 windows |

**All missions on one line:** 7 times over 5.0 yr; T0 2459846.479210 ± 0.000471, P 29.09025928 ± 2.2e-5 d; χ²ᵣ 1.254, scatter 1.602 min (median error 1.52 min). No flag.

![O − C of TOI-1899 b](figures/TOI-1899_b_oc.svg)

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1914 m/s, mass < 21.59 M Jup (95%), e held. The catalogue: K 59.82 m/s, 0.67 M Jup, e 0.044.

![TOI-1899 b folded, TESS](figures/TOI-1899_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1899 b subtracted; 136,037 points over 1875.85 d, white noise 6232 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.33169 d | 3788 | 1.05 | 6.238 | 4 | candidate |
| 50.76525 d | 1966 | 3.13 | 6.036 | 5 | candidate |
| 3.720791 d | 1553 | 0.447 | 5.852 | 52 | candidate |
| 2.213363 d | 1110 | 0.494 | 5.645 | 84 | candidate |
| 14.11671 d | 2261 | 0.955 | 5.322 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

