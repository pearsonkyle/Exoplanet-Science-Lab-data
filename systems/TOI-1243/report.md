# TOI-1243

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219698776 | 7 | 2 min | 110,727 | 2458683 to 2460340 |

## TOI-1243 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | folded (SNR 17.5) | — | 0.04360 +0.00239 −0.00208 | 87.03 +0.19 −0.17 | 0.914 +0.014 −0.015 | 17.64 +0.94 −0.77 | 1.014 +0.038 −0.039 | 1901 +214 −177 | ok, 33 windows |

TESS: too shallow to time transit by transit; all 47 transits folded at one period: T0 2459509.61361 ± 0.000754, P 4.6594944 ± 0.00000735 d, 1480 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 695.7 m/s, mass < 3.699 M Jup (95%), e held. The catalogue: K 4.6 m/s, 0.02422691 M Jup.

![TOI-1243 b folded, TESS](figures/TOI-1243_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1243 b subtracted; 110,268 points over 1656.18 d, white noise 2156 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.40715 d | 1480 | 1.15 | 6.093 | 3 | candidate |
| 52.76989 d | 2005 | 0.829 | 5.628 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 1.264937 d | 309.5 | 0.494 | 5.262 | 119 | candidate |
| 1.471508 d | 290.3 | 0.607 | 5.165 | 106 | candidate |
| 5.059119 d | 528.8 | 0.611 | 5.094 | 31 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

