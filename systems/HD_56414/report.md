# HD 56414

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 300038935 | 43 | 2 min | 711,581 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 0.5878 ppt. ZTF: none (south of its sky, or too bright).

## HD 56414 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | 30 | 11.2 | 0.02027 +0.00027 −0.00029 | 89.23 +0.27 −0.19 | 0.372 +0.077 −0.121 | 27.72 +1.13 −1.02 | 7.617 +0.045 −0.044 | 411 +11 −12 | ok, 30 windows |

**All missions on one line:** 30 times over 6.9 yr; T0 2459597.466115 ± 0.001470, P 29.04972080 ± 5.0e-5 d; χ²ᵣ 1.584, scatter 15.46 min (median error 11.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7965 ± 4830 ms/yr (ΔBIC -0.9117).

![O − C of HD 56414 b](figures/HD_56414_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 2425 m/s, mass < 39.92 M Jup (95%), e held.

![HD 56414 b folded, TESS](figures/HD_56414_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 56414 b subtracted; 694,171 points over 2720.54 d, white noise 633.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.37434 d | 111.5 | 3.42 | 6.146 | 17 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 26, 7.0σ; another planet's transit or a gap's edge?)) |
| 79.53226 d | 90.64 | 5.61 | 5.591 | 13 | candidate (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 5.8) |
| 94.98356 d | 117.2 | 2.89 | 5.44 | 14 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 17, 6.6σ; another planet's transit or a gap's edge?)) |
| 82.8314 d | 143.8 | 2.34 | 5.263 | 11 | candidate (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 6.2) |
| 25.23438 d | 90.65 | 1.48 | 5.176 | 42 | candidate (inconsistent depths: χ²/dof 2.5) |

![Periodogram, TESS](figures/residual_tess.svg)

