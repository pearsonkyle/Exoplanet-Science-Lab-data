# TOI-1386

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 343019899 | 8 | 30 min, 2 min | 105,470 | 2458739 to 2460610 |

## TOI-1386 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 2.42 | 0.05487 +0.00054 −0.00054 | 89.74 +0.17 −0.19 | 0.161 +0.115 −0.107 | 36.14 +0.48 −0.89 | 5.690 +0.038 −0.036 | 3011 +59 −58 | ok, 8 windows |

**All missions on one line:** 8 times over 5.0 yr; T0 2460095.920108 ± 0.000569, P 25.83844721 ± 2.5e-5 d; χ²ᵣ 0.8038, scatter 1.942 min (median error 2.42 min). No flag.

Period change (not significant): -607.9 ± 3060 ms/yr (ΔBIC 2.04).

![O − C of TOI-1386 b](figures/TOI-1386_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 432.5 m/s, mass < 6.503 M Jup (95%), e held. The catalogue: K 9.7 m/s, 0.14410292 M Jup, e 0.

![TOI-1386 b folded, TESS](figures/TOI-1386_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1386 b subtracted; 104,989 points over 1871.62 d, white noise 1218 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.21057 d | 404.6 | 7.54 | 6.188 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 76.30925 d | 404.6 | 7.54 | 6.188 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 57.86977 d | 745.9 | 1.96 | 5.975 | 4 | candidate |
| 79.67993 d | 653.8 | 2.13 | 5.949 | 3 | candidate |
| 43.11052 d | 702.3 | 1.8 | 5.657 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

