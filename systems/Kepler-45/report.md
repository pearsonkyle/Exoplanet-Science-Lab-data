# Kepler-45

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137899948 | 8 | 2 min | 147,629 | 2459391 to 2460559 |
| Kepler | kplr005794240 | 36 | 29 min, 59 s | 1,273,615 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 45.46 ppt. ZTF g: 15.8 d in 1 of 9 seasons (not reliable), rms beyond its errors 13.29 mmag (an upper bound). ZTF r: 15.74 d in 2 of 10 seasons, rms beyond its errors 7.466 mmag (an upper bound). Rotation period: **15.74 d** (ZTF r).

## Kepler-45 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 84 | folded (SNR 43.1) | — | 0.20777 +0.00347 −0.00376 | 87.13 +0.37 −0.34 | 0.547 +0.044 −0.056 | 10.89 +0.41 −0.37 | 1.859 +0.040 −0.039 | 43170 +1455 −1550 | ok, 84 windows |
| Kepler | 469 | 469 | 0.44 | — | — | — | — | — | — | no posterior, 469 windows |

TESS: too shallow to time transit by transit; all 93 transits folded at one period: T0 2459975.68494 ± 0.00132, P 2.4552406 ± 0.0000096 d, 40500 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 351 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 1.0 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 469 times over 4.0 yr; T0 2455796.864390 ± 0.000015, P 2.45524067 ± 9.1e-8 d; χ²ᵣ 1.141, scatter 0.5172 min (median error 0.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): 20.3 ± 14.8 ms/yr (ΔBIC 3.989).

![O − C of Kepler-45 b](figures/Kepler-45_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 488 times over 15.31 yr (Kepler 469, TESS 19): dP/dt 5.189 ± 6.72 ms/yr (ΔBIC 5.594). No flag; Q′★ above 1.2e+3 (95%) if the planet raises the tide.

![All published times of Kepler-45 b](figures/Kepler-45_b_baseline.svg)

![Kepler-45 b folded, TESS](figures/Kepler-45_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-45 b subtracted; 147,081 points over 1168.55 d, white noise 50080 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.91652 d | 27130 | 4.86 | 6.667 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 44.35006 d | 42760 | 0.643 | 6.588 | 4 | candidate |
| 66.72857 d | 31210 | 1.16 | 6.47 | 4 | candidate |
| 84.82877 d | 30580 | 1.63 | 6.201 | 3 | candidate |
| 3.566325 d | 13560 | 0.323 | 5.577 | 55 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-45 b subtracted; 1,270,547 points over 1459.46 d, white noise 3310 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.455197 d | 106.2 | 4.43 | 8.416 | 473 | residue (inconsistent depths: χ²/dof 2.5) |
| 31.92389 d | 374.8 | 4.41 | 8.173 | 35 | threshold |
| 4.910364 d | 126.9 | 4.72 | 7.432 | 238 | residue (inconsistent depths: χ²/dof 2.4) |
| 1.013529 d | 84.79 | 2.17 | 6.947 | 1142 | alias (inconsistent depths: χ²/dof 1.2) |
| 63.84256 d | 526 | 3.21 | 6.819 | 18 | alias (one transit deviates (epoch 3, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-45 b subtracted; 1,418,224 points over 5594.69 d, white noise 3445 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.92525 d | 338.5 | 5.47 | 9.088 | 39 | threshold |
| 63.8456 d | 522 | 3.33 | 7.595 | 20 | alias (one transit deviates (epoch 3, 4.2σ; another planet's transit or a gap's edge?)) |
| 78.55963 d | 468.9 | 4.71 | 7.592 | 18 | alias |
| 95.76213 d | 528.7 | 3.95 | 6.979 | 14 | candidate |
| 9.820596 d | 170.2 | 3.7 | 6.735 | 139 | residue (inconsistent depths: χ²/dof 2.8) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

