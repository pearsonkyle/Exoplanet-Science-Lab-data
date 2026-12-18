# NGTS-25

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290742484 | 1 | 2 min | 15,248 | 2461207 to 2461233 |

## NGTS-25 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 2.94 | 0.12948 +0.00337 −0.00316 | 88.52 +0.95 −0.81 | 0.248 +0.124 −0.158 | 9.60 +0.25 −0.30 | 2.475 +0.046 −0.045 | 16765 +883 −807 | ok, 8 windows |

**All missions on one line:** 8 times over 0.1 yr; T0 2461219.325404 ± 0.000738, P 2.82279514 ± 2.8e-4 d; χ²ᵣ 0.6145, scatter 2 min (median error 2.94 min). No flag.

![O − C of NGTS-25 b](figures/NGTS-25_b_oc.svg)

**Transits and velocities in one fit** (10 velocities: HARPS15 EGGS · DRS 3.3.6, 10; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 10200 m/s, mass < 70.52 M Jup (95%), e held. The catalogue: K 100 m/s, 0.639 M Jup, e 0.

![NGTS-25 b folded, TESS](figures/NGTS-25_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-25 b subtracted; 15,177 points over 26.2801 d, white noise 9746 ppm; periods 0.5 to 13.14 d; the periodogram's noise floor is SNR 2.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.896216 d | 6208 | 0.585 | 4.919 | 5 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.6921 d | 8165 | 0.762 | 4.834 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 1.672446 d | 4891 | 0.336 | 4.713 | 12 | candidate |
| 0.6829781 d | 3571 | 0.238 | 4.561 | 30 | candidate |
| 1.398641 d | 3581 | 0.491 | 4.486 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

