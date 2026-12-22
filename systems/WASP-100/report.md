# WASP-100

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38846515 | 43 | 2 min | 699,909 | 2458327 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 1.242 ppt. ZTF: none (south of its sky, or too bright).

## WASP-100 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 354 | 353 | 0.948 | 0.08303 +0.00021 −0.00027 | 84.29 +0.26 −0.19 | 0.544 +0.013 −0.019 | 5.47 +0.06 −0.05 | 3.766 +0.008 −0.008 | 6894 +35 −44 | ok, 89 windows |

TESS fit: 89 of 353 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 353 times over 7.4 yr; T0 2459580.473183 ± 0.000037, P 2.84938241 ± 1.1e-7 d; χ²ᵣ 1.078, scatter 1.111 min (median error 0.948 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7.405 ± 10.5 ms/yr (ΔBIC 5.326).

![O − C of WASP-100 b](figures/WASP-100_b_oc.svg)

**Transits and velocities in one fit** (25 velocities: CORALIE07 CORALIE · DRS 3.3.12, 25; left out as too coarse for this planet: Gaia RVS): K 217.50 +8.30 −6.90 m/s, mass 1.8490 +0.1760 −0.1720 M Jup (587.8 M⊕), e 0.023 +0.020 −0.016 (consistent with zero: under 0.0624 at 95%). The catalogue: K 213 m/s, 1.26 M Jup, e 0.

![WASP-100 b folded, TESS](figures/WASP-100_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-100 b subtracted; 696,954 points over 2718.76 d, white noise 1169 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.849381 d | 66.44 | 6.42 | 10.62 | 358 | residue (inconsistent depths: χ²/dof 3.1) |
| 1.42469 d | 59.49 | 3.84 | 10.29 | 698 | residue (inconsistent depths: χ²/dof 2.1) |
| 96.79887 d | 384.9 | 9.52 | 8.824 | 6 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 18, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.7σ (139 and 848 ppm): an eclipsing binary at 193.5977 d?) |
| 69.11267 d | 285.2 | 6.38 | 8.404 | 13 | threshold (inconsistent depths: χ²/dof 13.6) |
| 93.89171 d | 355.8 | 3.17 | 7.365 | 12 | alias (inconsistent depths: χ²/dof 12.3) |

![Periodogram, TESS](figures/residual_tess.svg)

