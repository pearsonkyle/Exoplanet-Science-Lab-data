# TOI-1262

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 365938305 | 10 | 2 min | 165,318 | 2458683 to 2460367 |

## TOI-1262 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 8.14 | 0.02581 +0.00060 −0.00063 | 89.06 +0.17 −0.17 | 0.552 +0.063 −0.075 | 33.65 +1.70 −1.81 | 4.097 +0.068 −0.057 | 666 +32 −32 | ok, 12 windows |

**All missions on one line:** 12 times over 4.6 yr; T0 2459570.770955 ± 0.001210, P 20.87786004 ± 7.2e-5 d; χ²ᵣ 0.9962, scatter 8.115 min (median error 8.14 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2439 ± 7350 ms/yr (ΔBIC 2.375).

![O − C of TOI-1262 b](figures/TOI-1262_b_oc.svg)

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 2153 m/s, mass < 28.85 M Jup (95%), e held.

![TOI-1262 b folded, TESS](figures/TOI-1262_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1262 b subtracted; 164,638 points over 1684.09 d, white noise 813 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.70899 d | 217.6 | 3.2 | 6.107 | 7 | candidate |
| 88.30371 d | 248.3 | 6.22 | 5.41 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.64443 d | 168.1 | 1.32 | 5.197 | 21 | candidate |
| 18.24869 d | 154.7 | 2.29 | 5.157 | 14 | candidate |
| 18.47049 d | 215.4 | 1.21 | 5.032 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

