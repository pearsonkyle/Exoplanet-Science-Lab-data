# NGTS-2

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 125739286 | 3 | 30 min, 2 min | 34,254 | 2458600 to 2461151 |

## NGTS-2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 0.839 | 0.09863 +0.00065 −0.00065 | 87.58 +0.68 −0.55 | 0.331 +0.065 −0.087 | 7.84 +0.21 −0.19 | 4.620 +0.024 −0.022 | 9727 +128 −127 | ok, 12 windows |

**All missions on one line:** 12 times over 7.0 yr; T0 2460122.954659 ± 0.000225, P 4.51112263 ± 1.0e-6 d; χ²ᵣ 1.617, scatter 2.829 min (median error 0.839 min). No flag.

No period stands out in the O − C.

Period change (not significant): -15.43 ± 125 ms/yr (ΔBIC 2.46).

![O − C of NGTS-2 b](figures/NGTS-2_b_oc.svg)

**Transits and velocities in one fit** (26 velocities: HARPS post-2015, 20; HARPS15 EGGS · DRS 3.3.6, 6; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 142.6 m/s, mass < 1.46 M Jup (95%), e 0.089 +0.182 −0.063 (consistent with zero: under 0.428 at 95%). The catalogue: K 65.8 m/s, 0.74 M Jup, e 0.

![NGTS-2 b folded, TESS](figures/NGTS-2_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-2 b subtracted; 34,114 points over 2550.94 d, white noise 1333 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 4.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.3349 d | 1139 | 2.8 | 7.501 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 31.79304 d | 1139 | 2.8 | 7.501 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 40.37165 d | 1104 | 2.58 | 7.415 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 37.96141 d | 1104 | 2.58 | 7.414 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 33.03135 d | 1104 | 2.58 | 7.414 | 2 | alias (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

