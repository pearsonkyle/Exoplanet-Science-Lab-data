# TOI-1794

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 286916251 | 6 | 2 min | 85,033 | 2458711 to 2460395 |

## TOI-1794 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 11 | 11.1 | 0.02446 +0.00058 −0.00070 | 87.35 +0.24 −0.23 | 0.633 +0.032 −0.041 | 13.64 +0.49 −0.45 | 3.965 +0.069 −0.060 | 598 +29 −34 | ok, 11 windows |

**All missions on one line:** 11 times over 4.6 yr; T0 2459223.712731 ± 0.001980, P 8.76557688 ± 3.0e-5 d; χ²ᵣ 0.3603, scatter 7.087 min (median error 11.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3524 ± 4620 ms/yr (ΔBIC 1.815).

![O − C of TOI-1794 b](figures/TOI-1794_b_oc.svg)

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 326.5 m/s, mass < 3.215 M Jup (95%), e held. The catalogue: K 2.8 m/s, 0.02737326 M Jup, e 0.

![TOI-1794 b folded, TESS](figures/TOI-1794_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1794 b subtracted; 84,715 points over 1683.38 d, white noise 887.6 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 6.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.89072 d | 668.2 | 1.55 | 7.565 | 3 | untested (single event: one transit carries 51% of the SNR²) |
| 78.77902 d | 377.2 | 6.95 | 7.543 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 68.93164 d | 377.2 | 6.95 | 7.543 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 59.08427 d | 377.2 | 6.95 | 7.543 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 51.69873 d | 377.2 | 6.95 | 7.543 | 2 | candidate (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

