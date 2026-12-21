# Kepler-424

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264508014 | 8 | 2 min | 147,155 | 2459420 to 2460584 |
| Kepler | kplr011046458 | 27 | 29 min, 59 s | 882,484 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 10.63 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-424 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | folded (SNR 20.3) | — | 0.37972 +0.18965 −0.16413 | 82.04 +1.20 −1.24 | 1.274 +0.200 −0.181 | 9.25 +0.31 −0.31 | 1.461 +0.064 −0.053 | 144186 +179990 −97706 | ok, 62 windows |
| Kepler | 298 | 295 | 0.974 | 0.11801 +0.01290 −0.00689 | 83.81 +0.25 −0.28 | 0.984 +0.021 −0.015 | 9.12 +0.24 −0.21 | 1.480 +0.009 −0.008 | 13927 +3212 −1578 | ok, not converged, 295 windows |

TESS: too shallow to time transit by transit; all 69 transits folded at one period: T0 2460002.08760 ± 0.00081, P 3.3118798 ± 0.00000798 d, 6630 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: Short cadence binned to 300 s in 174 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 295 times over 4.0 yr; T0 2455663.546091 ± 0.000044, P 3.31186436 ± 3.8e-7 d; χ²ᵣ 1.177, scatter 1.176 min (median error 0.974 min). No flag.

No period stands out in the O − C.

Period change (not significant): 88.55 ± 61.1 ms/yr (ΔBIC 3.214).

![O − C of Kepler-424 b](figures/Kepler-424_b_oc.svg)

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 52410 m/s, mass < 485.6 M Jup (95%), e held. The catalogue: K 140 m/s, 1.03 M Jup, e 0.

![Kepler-424 b folded, TESS](figures/Kepler-424_b_tess_fold.svg)

![Kepler-424 b folded, Kepler](figures/Kepler-424_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-424 b subtracted; 146,564 points over 1164.34 d, white noise 11560 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.18997 d | 5355 | 1.89 | 6.015 | 4 | candidate |
| 0.707989 d | 1190 | 0.349 | 4.856 | 288 | candidate |
| 24.76378 d | 3211 | 1.46 | 4.694 | 9 | candidate |
| 9.00978 d | 2377 | 0.963 | 4.538 | 23 | candidate |
| 1.77023 d | 1080 | 0.819 | 4.325 | 120 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-424 b subtracted; 880,428 points over 1459.45 d, white noise 1234 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.989309 d | 75.35 | 1.22 | 5.32 | 129 | candidate |
| 18.43803 d | 67.56 | 4.03 | 5.055 | 50 | alias |
| 56.11578 d | 185.8 | 1.61 | 5.016 | 18 | candidate |
| 36.79557 d | 137.9 | 1.67 | 4.687 | 28 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 5.0) |
| 46.22927 d | 183.5 | 1.2 | 4.61 | 17 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-424 b subtracted; 1,027,359 points over 5619.82 d, white noise 1276 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.01391 d | 339.2 | 0.564 | 6.365 | 21 | candidate (single event: one transit carries 51% of the SNR²) |
| 74.22544 d | 199 | 2.2 | 5.531 | 19 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 14, 7.2σ; another planet's transit or a gap's edge?)) |
| 80.07855 d | 252.1 | 1.33 | 5.464 | 16 | alias |
| 16.03957 d | 128.6 | 0.99 | 5.362 | 52 | alias |
| 56.11473 d | 197.1 | 1.5 | 5.154 | 19 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

