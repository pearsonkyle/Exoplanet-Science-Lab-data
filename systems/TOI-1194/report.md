# TOI-1194

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 147950620 | 9 | 2 min | 148,780 | 2458683 to 2460367 |

## TOI-1194 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 87 | 87 | 1.07 | 0.08346 +0.00050 −0.00052 | 83.73 +0.18 −0.15 | 0.831 +0.008 −0.010 | 7.61 +0.13 −0.11 | 1.622 +0.010 −0.009 | 6966 +84 −86 | ok, 87 windows |

**All missions on one line:** 87 times over 4.6 yr; T0 2459394.291436 ± 0.000079, P 2.31064475 ± 3.4e-7 d; χ²ᵣ 1.005, scatter 1.063 min (median error 1.07 min). No flag.

No period stands out in the O − C.

Period change (not significant): 32.12 ± 40.2 ms/yr (ΔBIC 3.825).

![O − C of TOI-1194 b](figures/TOI-1194_b_oc.svg)

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 411.9 m/s, mass < 2.654 M Jup (95%), e held. The catalogue: K 58.4 m/s, 0.37756222 M Jup, e 0.

![TOI-1194 b folded, TESS](figures/TOI-1194_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1194 b subtracted; 148,285 points over 1684.1 d, white noise 1263 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.23179 d | 615.3 | 2.02 | 5.825 | 3 | alias |
| 94.84769 d | 609.4 | 2.02 | 5.777 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 18.81155 d | 377.4 | 1.32 | 5.39 | 11 | candidate |
| 13.23052 d | 191.2 | 3.27 | 5.324 | 17 | candidate |
| 15.41173 d | 342.3 | 0.913 | 5.101 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

