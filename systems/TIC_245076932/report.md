# TIC 245076932

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 245076932 | 7 | 30 min, 10 min, 3 min, 2 min | 65,502 | 2458600 to 2461151 |

## TIC 245076932 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 6 | 3.46 | 0.07151 +0.00077 −0.00082 | 89.29 +0.18 −0.14 | 0.404 +0.064 −0.093 | 24.45 +0.93 −0.77 | 9.897 +0.082 −0.079 | 5113 +110 −116 | ok, 6 windows |

**All missions on one line:** 6 times over 6.9 yr; T0 2459789.938909 ± 0.000993, P 21.61384101 ± 2.1e-5 d; χ²ᵣ 0.5004, scatter 2.008 min (median error 3.46 min). No flag.

![O − C of TIC 245076932 b](figures/TIC_245076932_b_oc.svg)

**Transits and velocities in one fit** (64 velocities: Gaia RVS, 64): the sets are too coarse for this planet: K < 406.1 m/s, mass < 5.344 M Jup (95%), e held. The catalogue: K 38.53 m/s, 0.51 M Jup, e 0.428.

![TIC 245076932 b folded, TESS](figures/TIC_245076932_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 245076932 b subtracted; 65,206 points over 2551.55 d, white noise 1833 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.97279 d | 3402 | 3.21 | 17.71 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 68.7476 d | 2553 | 4.5 | 15.72 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 93.74672 d | 2552 | 4.5 | 15.72 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 85.93449 d | 2552 | 4.5 | 15.72 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 94.95787 d | 2650 | 4.14 | 15.57 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

