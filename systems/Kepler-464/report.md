# Kepler-464

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27239696 | 11 | 30 min, 10 min, 3 min, 2 min | 95,116 | 2458683 to 2460559 |
| Kepler | kplr011250587 | 29 | 29 min, 59 s | 772,269 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 3.385 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 16.58 mmag (an upper bound).

## Kepler-464 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 6.59) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | 168 | 6.35 | 0.02012 +0.00025 −0.00025 | 87.46 +0.54 −0.47 | 0.458 +0.064 −0.083 | 10.31 +0.44 −0.39 | 4.912 +0.031 −0.033 | 405 +10 −10 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.59; 7.1 and above the same search at other phases are needed).

Kepler fit: 56 of 168 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 168 times over 4.0 yr; T0 2455612.893042 ± 0.000378, P 7.25697224 ± 7.0e-6 d; χ²ᵣ 1.568, scatter 10.17 min (median error 6.35 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 540.9 ± 1220 ms/yr (ΔBIC 4.817).

![O − C of Kepler-464 b](figures/Kepler-464_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 3181 m/s, mass < 35.11 M Jup (95%), e held.

![Kepler-464 b folded, Kepler](figures/Kepler-464_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-464 b subtracted; 94,587 points over 1875.84 d, white noise 2416 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.58694 d | 1858 | 6.42 | 6.187 | 3 | candidate |
| 80.6873 d | 1933 | 2.99 | 6.032 | 4 | candidate (single event: one transit carries 57% of the SNR²) |
| 85.38788 d | 1735 | 3.29 | 5.913 | 5 | candidate |
| 7.635568 d | 853.6 | 1.33 | 5.885 | 31 | unstable |
| 42.59047 d | 1206 | 4.22 | 5.857 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-464 b subtracted; 770,244 points over 1470.42 d, white noise 98.87 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7906029 d | 5.151 | 6.27 | 6.394 | 1612 | alias |
| 1.242972 d | 9.687 | 2.96 | 6.392 | 1014 | alias (inconsistent depths: χ²/dof 1.2) |
| 0.6820096 d | 6.502 | 3.56 | 6.344 | 1861 | alias (one transit deviates (epoch 929, -3.9σ; another planet's transit or a gap's edge?)) |
| 23.54172 d | 28.44 | 5.62 | 6.209 | 56 | alias |
| 1.091024 d | 8.686 | 2.83 | 6.008 | 1166 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-464 b subtracted; 865,195 points over 5605.67 d, white noise 457.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.75036 d | 39.95 | 9.36 | 6.08 | 19 | alias |
| 46.54085 d | 64.01 | 2.07 | 6.048 | 33 | candidate |
| 72.9023 d | 72.23 | 2.61 | 6.025 | 21 | candidate |
| 44.73973 d | 38.17 | 6.16 | 6.001 | 34 | alias |
| 45.94357 d | 54.76 | 2.43 | 5.589 | 33 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

