# TOI-1758

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 367858035 | 11 | 2 min | 174,390 | 2458791 to 2460663 |

## TOI-1758 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 3.08 | 0.04042 +0.00064 −0.00070 | 89.16 +0.14 −0.15 | 0.558 +0.064 −0.072 | 37.98 +1.84 −2.10 | 3.662 +0.041 −0.040 | 1634 +52 −56 | ok, 11 windows |

**All missions on one line:** 11 times over 5.0 yr; T0 2459945.480024 ± 0.000708, P 20.70514949 ± 2.2e-5 d; χ²ᵣ 1.066, scatter 3.666 min (median error 3.08 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4160 ± 2940 ms/yr (ΔBIC 0.2682).

![O − C of TOI-1758 b](figures/TOI-1758_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 294.5 m/s, mass < 3.787 M Jup (95%), e held. The catalogue: K 1.8 m/s, 0.02170983 M Jup, e 0.

![TOI-1758 b folded, TESS](figures/TOI-1758_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1758 b subtracted; 173,612 points over 1872.13 d, white noise 1092 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.70056 d | 997.2 | 1.49 | 7.623 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 77.10573 d | 1296 | 3.17 | 7.32 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 95.77076 d | 911 | 1.61 | 7.287 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 47.56239 d | 394.3 | 2.08 | 7.059 | 8 | candidate (single event: one transit carries 53% of the SNR²) |
| 88.60028 d | 895.7 | 1.77 | 6.991 | 2 | alias (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

