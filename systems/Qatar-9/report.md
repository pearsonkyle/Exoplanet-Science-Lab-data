# Qatar-9

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 149918151 | 6 | 30 min, 2 min | 57,228 | 2458683 to 2460367 |

## Qatar-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | 80 | 1.44 | 0.14800 +0.00128 −0.00116 | 89.00 +0.68 −0.82 | 0.127 +0.100 −0.085 | 7.25 +0.07 −0.11 | 1.858 +0.013 −0.012 | 21904 +380 −343 | ok, 80 windows |

**All missions on one line:** 80 times over 4.6 yr; T0 2459722.308407 ± 0.000105, P 1.54077557 ± 2.9e-7 d; χ²ᵣ 0.7466, scatter 1.337 min (median error 1.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): -8.317 ± 36.5 ms/yr (ΔBIC 4.33).

![O − C of Qatar-9 b](figures/Qatar-9_b_oc.svg)

**Transits and velocities in one fit** (55 velocities: Gaia RVS, 55): the sets are too coarse for this planet: K < 4656 m/s, mass < 21.57 M Jup (95%), e held. The catalogue: K 259 m/s, 1.19 M Jup, e 0.

![Qatar-9 b folded, TESS](figures/Qatar-9_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-9 b subtracted; 56,948 points over 1684.06 d, white noise 5365 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.52927 d | 2791 | 0.666 | 6.523 | 10 | candidate |
| 0.5176289 d | 317 | 2.26 | 5.825 | 239 | alias |
| 13.86786 d | 953.4 | 4 | 5.36 | 12 | candidate |
| 1.467769 d | 878 | 0.741 | 5.349 | 51 | residue |
| 9.580815 d | 1862 | 0.96 | 5.024 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

