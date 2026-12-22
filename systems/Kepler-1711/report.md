# Kepler-1711

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273778951 | 9 | 30 min, 10 min, 2 min | 88,048 | 2458683 to 2460559 |
| Kepler | kplr006803202 | 25 | 29 min, 59 s | 602,213 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 5.781 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1711 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | 52 | 14 | 0.01594 +0.00037 −0.00032 | 89.49 +0.37 −0.47 | 0.265 +0.198 −0.188 | 29.43 +1.03 −2.32 | 5.354 +0.067 −0.062 | 254 +12 −10 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 52 times over 3.9 yr; T0 2455629.484333 ± 0.001610, P 21.06072871 ± 7.9e-5 d; χ²ᵣ 1.581, scatter 19.49 min (median error 14 min). No flag.

No period stands out in the O − C.

Period change (not significant): 22430 ± 14400 ms/yr (ΔBIC 0.1299).

![O − C of Kepler-1711 b](figures/Kepler-1711_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1711 b folded, Kepler](figures/Kepler-1711_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1711 b subtracted; 87,668 points over 1875.84 d, white noise 4525 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5554465 d | 400.1 | 3.92 | 8.333 | 420 | threshold |
| 98.01089 d | 12740 | 1.7 | 8.038 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 65.46622 d | 8339 | 1.85 | 6.595 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 88.91004 d | 7682 | 3.65 | 6.533 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.110837 d | 507.5 | 2.84 | 6.444 | 209 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1711 b subtracted; 600,709 points over 1470.42 d, white noise 131.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.9928 d | 110 | 2.01 | 6.873 | 18 | candidate |
| 84.57792 d | 111 | 2.06 | 6.573 | 16 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 2, 5.3σ; another planet's transit or a gap's edge?)) |
| 50.24425 d | 57.35 | 4.17 | 5.983 | 25 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 5, 8.1σ; another planet's transit or a gap's edge?)) |
| 3.941145 d | 30.62 | 1.01 | 5.625 | 109 | alias |
| 0.8350286 d | 18.09 | 0.56 | 5.398 | 457 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1711 b subtracted; 688,645 points over 5605.67 d, white noise 137.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.96764 d | 100.8 | 2.85 | 6.237 | 14 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 2, 5.7σ; another planet's transit or a gap's edge?)) |
| 50.24414 d | 64.01 | 3.5 | 6.087 | 30 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 5, 7.8σ; another planet's transit or a gap's edge?)) |
| 38.29729 d | 74.06 | 1.49 | 5.358 | 37 | candidate |
| 42.36389 d | 53.53 | 2.14 | 4.045 | 32 | alias |
| 36.16294 d | 59.94 | 1.36 | 3.992 | 30 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

