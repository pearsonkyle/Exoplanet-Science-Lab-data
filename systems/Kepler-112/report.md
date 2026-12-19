# Kepler-112

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272943597 | 9 | 30 min, 10 min, 2 min | 88,046 | 2458683 to 2460559 |
| Kepler | kplr007626506 | 34 | 29 min, 59 s | 1,166,975 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 8.086 ppt. ZTF g: no period in 6 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 12.19 d in 1 of 7 seasons (not reliable), rms beyond its errors 0.7336 mmag (an upper bound).

## Kepler-112 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 4.38) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | 150 | 4.62 | 0.02601 +0.00025 −0.00023 | 89.24 +0.45 −0.35 | 0.243 +0.102 −0.140 | 18.24 +0.46 −0.58 | 3.513 +0.016 −0.015 | 677 +13 −12 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.38; 7.1 and above the same search at other phases are needed).

Kepler fit: 75 of 150 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 150 times over 4.0 yr; T0 2455614.489996 ± 0.000220, P 8.40887243 ± 5.3e-6 d; χ²ᵣ 1.04, scatter 4.581 min (median error 4.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): 306.3 ± 906 ms/yr (ΔBIC 4.892).

![O − C of Kepler-112 b](figures/Kepler-112_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.597 +0.120 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.02560 +0.00039 −0.00040, i 89.26 +0.49 −0.42°, b 0.233 +0.120 −0.152, a/R★ 18.14 +0.45 −0.66.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 4674 m/s, mass < 41.39 M Jup (95%), e held.

![Kepler-112 b folded, Kepler](figures/Kepler-112_b_kepler_fold.svg)

## Kepler-112 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 43 | 4.84 | 0.02685 +0.00029 −0.00034 | 89.40 +0.13 −0.11 | 0.428 +0.060 −0.081 | 40.58 +1.45 −1.35 | 5.024 +0.032 −0.027 | 721 +15 −18 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**All missions on one line:** 43 times over 3.9 yr; T0 2455634.039597 ± 0.000506, P 28.57423759 ± 4.2e-5 d; χ²ᵣ 1.188, scatter 5.491 min (median error 4.84 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5738 ± 6940 ms/yr (ΔBIC 2.949).

![O − C of Kepler-112 c](figures/Kepler-112_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.597 +0.120 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.02672 +0.00037 −0.00038, i 89.43 +0.09 −0.12°, b 0.410 +0.070 −0.058, a/R★ 41.00 +1.01 −1.50.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 12600 m/s, mass < 184.6 M Jup (95%), e held.

![Kepler-112 c folded, Kepler](figures/Kepler-112_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-112 b, Kepler-112 c subtracted; 87,680 points over 1875.84 d, white noise 7701 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.50816 d | 12130 | 2.06 | 7.619 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 97.86539 d | 16430 | 2.25 | 7.385 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 71.76956 d | 7856 | 2.06 | 7.165 | 4 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 15, 3.5σ; another planet's transit or a gap's edge?)) |
| 99.00986 d | 11420 | 2.45 | 6.869 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 64.06603 d | 11200 | 1.9 | 6.794 | 3 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-112 b, Kepler-112 c subtracted; 1,164,097 points over 1459.45 d, white noise 778.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.15148 d | 55.61 | 0.716 | 6.292 | 156 | candidate |
| 1.500556 d | 31.6 | 0.585 | 5.943 | 525 | alias |
| 1.99441 d | 25.56 | 1.13 | 5.811 | 461 | alias |
| 4.044887 d | 40.46 | 0.925 | 5.765 | 194 | candidate |
| 2.157719 d | 35.13 | 0.632 | 5.736 | 362 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-112 b, Kepler-112 c subtracted; 1,251,777 points over 5594.7 d, white noise 788.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.89848 d | 97.95 | 2.35 | 6.623 | 33 | alias |
| 75.67187 d | 114.1 | 2.25 | 5.883 | 19 | alias |
| 53.74135 d | 92.92 | 1.92 | 5.214 | 27 | candidate |
| 42.00533 d | 122.9 | 0.79 | 5.175 | 26 | alias |
| 26.43373 d | 65.69 | 1.65 | 4.917 | 56 | unstable |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

