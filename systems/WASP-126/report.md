# WASP-126

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 25155310 | 42 | 2 min | 680,185 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 1.32 ppt. ZTF: none (south of its sky, or too bright).

## WASP-126 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 291 | 290 | 1.04 | 0.07753 +0.00032 −0.00022 | 89.19 +0.53 −0.70 | 0.112 +0.094 −0.073 | 7.88 +0.04 −0.11 | 3.428 +0.008 −0.007 | 6012 +50 −35 | ok, 97 windows |

TESS fit: 97 of 290 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 290 times over 7.4 yr; T0 2459547.660610 ± 0.000042, P 3.28878696 ± 1.5e-7 d; χ²ᵣ 0.9524, scatter 1.075 min (median error 1.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): -0.9692 ± 14 ms/yr (ΔBIC 5.665).

![O − C of WASP-126 b](figures/WASP-126_b_oc.svg)

**Transits and velocities in one fit** (108 velocities: CORALIE07 CORALIE · DRS 3.3.12, 21; CORALIE14 CORALIE · DRS 3.3.12, 20; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 58; CORALIE24 CORALIE · DRS 3.3.12, 9; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.789 m/s, mass < 0.04415 M Jup (95%), e 0.086 +0.157 −0.062 (consistent with zero: under 0.426 at 95%). The catalogue: K 36 m/s, 0.28411415 M Jup, e 0.18.

![WASP-126 b folded, TESS](figures/WASP-126_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-126 b subtracted; 677,292 points over 2720.54 d, white noise 1338 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.288789 d | 63.91 | 5.63 | 9.017 | 297 | residue (inconsistent depths: χ²/dof 2.5) |
| 6.577485 d | 86.38 | 6.03 | 8.721 | 142 | residue (inconsistent depths: χ²/dof 1.9) |
| 100.0004 d | 763.9 | 0.884 | 6.025 | 6 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 25, 7.9σ; another planet's transit or a gap's edge?)) |
| 45.57566 d | 329.9 | 1.5 | 5.815 | 18 | candidate |
| 23.02191 d | 106.9 | 5.4 | 5.604 | 42 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

