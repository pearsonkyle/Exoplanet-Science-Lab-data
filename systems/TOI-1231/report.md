# TOI-1231

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 447061717 | 7 | 2 min | 115,243 | 2458544 to 2461074 |

## TOI-1231 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 1.01 | 0.07410 +0.00076 −0.00078 | 89.84 +0.11 −0.12 | 0.169 +0.121 −0.112 | 59.99 +0.86 −1.65 | 3.242 +0.026 −0.023 | 5491 +113 −116 | ok, 5 windows |

**All missions on one line:** 5 times over 6.0 yr; T0 2459582.202391 ± 0.000320, P 24.24555351 ± 8.7e-6 d; χ²ᵣ 0.712, scatter 0.6888 min (median error 1.01 min). No flag.

![O − C of TOI-1231 b](figures/TOI-1231_b_oc.svg)

**Transits and velocities in one fit** (13 velocities: ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 13; left out as too coarse for this planet: Gaia RVS): K 7.71 +0.61 −0.59 m/s, mass 0.0676 +0.0062 −0.0059 M Jup (21.5 M⊕), e 0.040 +0.037 −0.028 (consistent with zero: under 0.105 at 95%). The catalogue: K 5.6 m/s, 0.04845382 M Jup, e 0.087.

![TOI-1231 b folded, TESS](figures/TOI-1231_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1231 b subtracted; 98,699 points over 2529.66 d, white noise 1385 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.33485 d | 804.3 | 3.12 | 7.037 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 90.31393 d | 804.3 | 3.12 | 7.037 | 2 | untested (single event: one transit carries 66% of the SNR²) |
| 37.51628 d | 791.6 | 1.46 | 6.443 | 4 | candidate |
| 2.976342 d | 399.1 | 0.43 | 5.945 | 46 | candidate |
| 14.80305 d | 548.7 | 1.59 | 5.839 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

