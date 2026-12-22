# Kepler-483

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137342400 | 9 | 30 min, 10 min, 2 min | 89,530 | 2458683 to 2460559 |
| Kepler | kplr006442377 | 25 | 29 min, 59 s | 602,207 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.866 ppt. ZTF g: 7.998 d in 1 of 17 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-483 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 40 | 9.74 | 0.01964 +0.00027 −0.00029 | 89.18 +0.19 −0.17 | 0.464 +0.071 −0.088 | 32.22 +1.43 −1.46 | 6.513 +0.055 −0.049 | 386 +11 −11 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 3.9 yr; T0 2455632.561074 ± 0.001090, P 30.22904529 ± 8.7e-5 d; χ²ᵣ 1.135, scatter 11.63 min (median error 9.74 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7304 ± 14100 ms/yr (ΔBIC 3.384).

![O − C of Kepler-483 b](figures/Kepler-483_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 10530 m/s, mass < 211.8 M Jup (95%), e held.

![Kepler-483 b folded, Kepler](figures/Kepler-483_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-483 b subtracted; 89,118 points over 1875.84 d, white noise 5009 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.09308 d | 5272 | 3.61 | 7.345 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 73.90043 d | 2979 | 8.46 | 7.01 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 95.57324 d | 4388 | 3.96 | 6.915 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 81.23678 d | 4144 | 3.97 | 6.786 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 2.388442 d | 1046 | 1.52 | 6.771 | 96 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-483 b subtracted; 600,661 points over 1470.42 d, white noise 130.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.7958 d | 92.01 | 2.31 | 5.838 | 18 | alias |
| 7.112675 d | 50.79 | 0.704 | 5.702 | 54 | alias |
| 0.5361297 d | 12.35 | 0.9 | 5.686 | 709 | alias |
| 2.412576 d | 21.37 | 1.31 | 5.616 | 391 | alias |
| 3.216797 d | 23.64 | 1.32 | 5.384 | 295 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-483 b subtracted; 690,043 points over 5605.67 d, white noise 136.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.03623 d | 71.48 | 3.85 | 5.646 | 18 | alias |
| 95.22941 d | 88.64 | 3.05 | 5.583 | 16 | alias |
| 21.94088 d | 38.5 | 3.46 | 5.503 | 70 | alias |
| 21.04648 d | 30.15 | 4.92 | 5.282 | 74 | alias |
| 21.63271 d | 39.07 | 2.69 | 4.831 | 68 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

