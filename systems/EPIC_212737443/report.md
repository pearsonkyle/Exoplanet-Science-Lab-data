# EPIC 212737443

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 670036 | 1 | 2 min | 10,234 | 2460775 to 2460799 |
| K2 | ktwo212737443 | 1 | 29 min | 3,375 | 2457218 to 2457296 |

## EPIC 212737443 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 6 | 13 | 0.03643 +0.00108 −0.00110 | 89.82 +0.13 −0.19 | 0.098 +0.097 −0.070 | 30.07 +0.82 −0.81 | 3.556 +0.097 −0.100 | 1327 +80 −79 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457248.541336 ± 0.004690, P 13.60999372 ± 3.0e-3 d; χ²ᵣ 1.967, scatter 13.06 min (median error 13 min). No flag.

![O − C of EPIC 212737443 b](figures/EPIC_212737443_b_oc.svg)

**All 2 planets of the star in one fit** (K2; one stellar density, 2.799 +0.271 −0.234 g/cm³, every a/R★ from it): Rp/R★ 0.03644 +0.00102 −0.00122, i 89.82 +0.13 −0.19°, b 0.097 +0.095 −0.071, a/R★ 30.15 +0.94 −0.87.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 9620 m/s, mass < 88.47 M Jup (95%), e held.

![EPIC 212737443 b folded, K2](figures/EPIC_212737443_b_k2_fold.svg)

## EPIC 212737443 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 21.2 | 0.04045 +0.00301 −0.00316 | 89.55 +0.06 −0.05 | 0.726 +0.068 −0.088 | 91.58 +3.80 −3.41 | 4.067 +0.380 −0.368 | 1636 +253 −246 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**All 2 planets of the star in one fit** (K2; one stellar density, 2.799 +0.271 −0.234 g/cm³, every a/R★ from it): Rp/R★ 0.04122 +0.00288 −0.00306, i 89.49 +0.05 −0.04°, b 0.770 +0.059 −0.069, a/R★ 85.98 +2.68 −2.46.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 27120 m/s, mass < 627.6 M Jup (95%), e held.

![EPIC 212737443 c folded, K2](figures/EPIC_212737443_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 212737443 b, EPIC 212737443 c subtracted; 10,144 points over 23.69 d, white noise 15320 ppm; periods 0.5 to 9.3281 d; the periodogram's noise floor is SNR 2.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.409473 d | 22470 | 0.545 | 5.685 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 6.751009 d | 14780 | 0.771 | 5.428 | 3 | alias (single event: one transit carries 60% of the SNR²) |
| 6.540207 d | 20700 | 0.536 | 5.187 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 3.844928 d | 20060 | 0.379 | 5.181 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 5.635187 d | 11970 | 1.24 | 4.924 | 3 | candidate (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 212737443 b, EPIC 212737443 c subtracted; 3,285 points over 78.3968 d, white noise 298.7 ppm; periods 0.5 to 39.198 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.18527 d | 4205 | 0.81 | 11.37 | 0 |  (0 transits with data) |
| 33.00531 d | 2588 | 3.31 | 10.83 | 1 | alias (1 transit with data) |
| 17.59922 d | 2699 | 0.899 | 10.51 | 0 | alias (0 transits with data) |
| 26.06179 d | 2169 | 1.22 | 10.33 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 2, -3.2σ; another planet's transit or a gap's edge?)) |
| 8.252332 d | 1505 | 0.759 | 9.47 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

