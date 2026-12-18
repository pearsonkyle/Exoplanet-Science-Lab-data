# TOI-1728

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 285048486 | 3 | 2 min | 45,285 | 2458843 to 2460340 |

## TOI-1728 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 1.26 | 0.06892 +0.00097 −0.00105 | 88.53 +0.70 −0.51 | 0.332 +0.098 −0.152 | 13.56 +0.51 −0.53 | 1.920 +0.016 −0.015 | 4751 +135 −144 | ok, 20 windows |

**All missions on one line:** 20 times over 4.1 yr; T0 2459555.521066 ± 0.000191, P 3.49140175 ± 1.1e-6 d; χ²ᵣ 1.074, scatter 1.201 min (median error 1.26 min). No flag.

No period stands out in the O − C.

Period change (not significant): 444.6 ± 165 ms/yr (ΔBIC -4.781).

![O − C of TOI-1728 b](figures/TOI-1728_b_oc.svg)

**Transits and velocities in one fit** (52 velocities: Gaia RVS, 52): the sets are too coarse for this planet: K < 558.9 m/s, mass < 3.136 M Jup (95%), e held. The catalogue: K 15.12 m/s, 0.08425888 M Jup, e 0.057.

![TOI-1728 b folded, TESS](figures/TOI-1728_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1728 b subtracted; 45,094 points over 1497.02 d, white noise 1597 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.635383 d | 1048 | 0.548 | 6.786 | 9 | candidate |
| 6.949828 d | 928.1 | 0.476 | 5.749 | 9 | alias |
| 0.5453168 d | 277.7 | 0.361 | 5.343 | 116 | candidate |
| 0.9782422 d | 312.1 | 0.511 | 5.303 | 64 | candidate |
| 3.310668 d | 568.1 | 0.488 | 5.284 | 20 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

