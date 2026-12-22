# Kepler-643

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159311390 | 10 | 30 min, 10 min, 2 min | 102,863 | 2458683 to 2460559 |
| Kepler | kplr007277317 | 18 | 29 min, 59 s | 582,133 | 2455003 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 8.398 ppt. ZTF g: 7.704 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-643 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.9) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 40 | 3.64 | 0.03928 +0.00030 −0.00030 | 86.81 +0.19 −0.20 | 0.616 +0.024 −0.024 | 11.09 +0.24 −0.26 | 9.447 +0.033 −0.033 | 1543 +24 −24 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.9; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 3.8 yr; T0 2455795.183506 ± 0.000432, P 16.33887241 ± 1.8e-5 d; χ²ᵣ 1.412, scatter 4.312 min (median error 3.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1357 ± 2910 ms/yr (ΔBIC 3.382).

![O − C of Kepler-643 b](figures/Kepler-643_b_oc.svg)

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 5446 m/s, mass < 63.24 M Jup (95%), e held.

![Kepler-643 b folded, Kepler](figures/Kepler-643_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-643 b subtracted; 102,306 points over 1875.84 d, white noise 5538 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.54601 d | 6013 | 3.06 | 7.471 | 3 | candidate |
| 97.34564 d | 5690 | 3.32 | 7.284 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 57.71109 d | 3856 | 5.46 | 6.664 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 80.08902 d | 3350 | 7.05 | 6.604 | 3 | candidate |
| 72.71111 d | 3173 | 7.05 | 6.419 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-643 b subtracted; 580,362 points over 1388.16 d, white noise 828.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.60136 d | 138.9 | 4.6 | 6.065 | 13 | candidate |
| 21.80529 d | 96.36 | 3.2 | 5.39 | 30 | residue (one transit deviates (epoch 46, 4.6σ; another planet's transit or a gap's edge?)) |
| 11.20542 d | 57.63 | 4.78 | 5.36 | 57 | alias |
| 4.699912 d | 55.91 | 1.77 | 5.128 | 139 | alias |
| 7.267981 d | 53.78 | 2.84 | 4.926 | 90 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-643 b subtracted; 682,851 points over 5556.44 d, white noise 870.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.60169 d | 137.4 | 4.6 | 6.273 | 19 | alias |
| 28.76431 d | 108.3 | 2.45 | 4.764 | 30 | candidate |
| 33.73024 d | 62.28 | 7.42 | 4.521 | 27 | alias |
| 37.82851 d | 88.1 | 4.17 | 4.385 | 24 | alias |
| 40.40148 d | 93.57 | 3.55 | 4.195 | 22 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

