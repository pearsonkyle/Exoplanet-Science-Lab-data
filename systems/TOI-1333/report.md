# TOI-1333

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 395171208 | 4 | 30 min, 2 min | 40,426 | 2458711 to 2460395 |

## TOI-1333 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 1.24 | 0.07537 +0.00051 −0.00054 | 86.02 +0.61 −0.53 | 0.462 +0.049 −0.059 | 7.17 +0.21 −0.20 | 4.576 +0.023 −0.023 | 5681 +77 −81 | ok, 18 windows |

**All missions on one line:** 18 times over 4.6 yr; T0 2459777.166122 ± 0.000500, P 4.72018626 ± 4.2e-6 d; χ²ᵣ 6.355, scatter 6.043 min (median error 1.24 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -163.8 ± 504 ms/yr (ΔBIC 2.219).

![O − C of TOI-1333 b](figures/TOI-1333_b_oc.svg)

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the sets are too coarse for this planet: K < 796.7 m/s, mass < 8.666 M Jup (95%), e held. The catalogue: K 223 m/s, 2.37 M Jup, e 0.073.

![TOI-1333 b folded, TESS](figures/TOI-1333_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1333 b subtracted; 40,233 points over 1683.32 d, white noise 251.2 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.53208 d | 974.7 | 14.4 | 7.064 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 40.49029 d | 975 | 14.4 | 7.064 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 57.53756 d | 964.9 | 14.4 | 7.06 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 52.05922 d | 960.9 | 14.3 | 7.058 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 43.72974 d | 960.5 | 14.3 | 7.058 | 2 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

