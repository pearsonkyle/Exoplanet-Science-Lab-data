# Kepler-1714

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270698316 | 9 | 2 min, 10 min | 114,602 | 2458683 to 2460559 |
| Kepler | kplr009592705 | 35 | 29 min, 59 s | 1,240,197 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.462 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1714 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | 99 | 7.21 | 0.01417 +0.00019 −0.00020 | 87.25 +0.75 −0.60 | 0.522 +0.075 −0.117 | 10.85 +0.76 −0.63 | 6.307 +0.027 −0.026 | 201 +5 −5 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 75 windows (the model integrates over the longer exposure).

Kepler fit: 50 of 99 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 99 times over 4.0 yr; T0 2455924.775900 ± 0.000489, P 10.27532906 ± 1.3e-5 d; χ²ᵣ 1.483, scatter 11.4 min (median error 7.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2711 ± 2000 ms/yr (ΔBIC 1.87).

![O − C of Kepler-1714 b](figures/Kepler-1714_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 882.8 m/s, mass < 12.1 M Jup (95%), e held.

![Kepler-1714 b folded, Kepler](figures/Kepler-1714_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1714 b subtracted; 114,096 points over 1875.85 d, white noise 1377 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6096679 d | 85.21 | 11.3 | 14.04 | 383 | threshold |
| 1.223391 d | 118.7 | 7.9 | 11.49 | 189 | candidate |
| 2.446585 d | 146.8 | 6.44 | 9.067 | 96 | alias |
| 1.822974 d | 104.5 | 8.15 | 8.446 | 127 | threshold |
| 3.657912 d | 146.7 | 7.22 | 7.913 | 65 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1714 b subtracted; 1,235,032 points over 1470.43 d, white noise 195.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.79203 d | 21.44 | 7.38 | 7.091 | 73 | candidate |
| 4.595351 d | 26.27 | 0.822 | 6.589 | 183 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 216, 15.2σ; another planet's transit or a gap's edge?)) |
| 50.09078 d | 39.9 | 4.69 | 6.567 | 25 | candidate (single event: one transit carries 54% of the SNR²) |
| 2.503177 d | 7 | 7.54 | 6.056 | 481 | alias (one transit deviates (epoch 424, 5.4σ; another planet's transit or a gap's edge?)) |
| 3.206553 d | 7.573 | 7.83 | 5.861 | 371 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1714 b subtracted; 1,349,322 points over 5605.67 d, white noise 204.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.0907 d | 42.32 | 4.48 | 7.555 | 30 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 19, 7.7σ; another planet's transit or a gap's edge?)) |
| 10.98773 d | 16.9 | 3.94 | 5.926 | 132 | alias (inconsistent depths: χ²/dof 1.6) |
| 6.705386 d | 8.619 | 9.15 | 5.55 | 218 | candidate (inconsistent depths: χ²/dof 1.5) |
| 1.223097 d | 4.653 | 5.31 | 5.478 | 1167 | candidate (inconsistent depths: χ²/dof 1.2) |
| 2.433454 d | 6.186 | 6.03 | 5.447 | 591 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

