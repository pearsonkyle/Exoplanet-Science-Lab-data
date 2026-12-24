# Kepler-427

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158668572 | 1 | 2 min | 13,317 | 2460480 to 2460506 |
| Kepler | kplr007950644 | 22 | 29 min, 59 s | 479,399 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 27.04 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-427 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.48) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | 116 | 0.606 | 0.09071 +0.00033 −0.00033 | 89.07 +0.11 −0.09 | 0.308 +0.027 −0.033 | 19.07 +0.18 −0.16 | 4.316 +0.006 −0.005 | 8229 +60 −60 | ok, not converged, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.48; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 116 times over 4.0 yr; T0 2455680.100627 ± 0.000039, P 10.29099444 ± 9.9e-7 d; χ²ᵣ 1.059, scatter 0.8962 min (median error 0.606 min). No flag.

No period stands out in the O − C.

Period change (not significant): -268.5 ± 169 ms/yr (ΔBIC 2.076).

![O − C of Kepler-427 b](figures/Kepler-427_b_oc.svg)

**Transits and velocities in one fit** (7 velocities: Gaia RVS, 7): the sets are too coarse for this planet: K < 18.29 m/s, mass < 0.1219 M Jup (95%), e held. The catalogue: K 29.8 m/s, 0.29 M Jup, e 0.57.

![Kepler-427 b folded, Kepler](figures/Kepler-427_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-427 b subtracted; 13,218 points over 26.4087 d, white noise 17610 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.538009 d | 10420 | 2 | 5.018 | 3 | unstable (single event: one transit carries 69% of the SNR²) |
| 1.000902 d | 6333 | 0.575 | 4.816 | 19 | candidate |
| 5.509717 d | 10270 | 0.934 | 4.585 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 2.223966 d | 6600 | 0.985 | 4.545 | 9 | candidate |
| 6.994519 d | 11180 | 2.15 | 4.522 | 3 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-427 b subtracted; 478,236 points over 1459.45 d, white noise 201.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.37123 d | 37.23 | 2.84 | 6.859 | 287 | alias |
| 86.00357 d | 158.8 | 2.74 | 6.814 | 16 | candidate (one transit deviates (epoch 7, -2.9σ; another planet's transit or a gap's edge?)) |
| 2.185493 d | 24.22 | 3.18 | 6.69 | 576 | alias |
| 3.650648 d | 24.19 | 4.92 | 6.452 | 346 | alias |
| 0.6860622 d | 27.58 | 0.69 | 6.269 | 429 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-427 b subtracted; 491,626 points over 5541.79 d, white noise 202.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.71309 d | 96.33 | 2.96 | 6.082 | 33 | alias (one transit deviates (epoch 28, 3.4σ; another planet's transit or a gap's edge?)) |
| 14.91471 d | 41.02 | 5.71 | 5.844 | 84 | alias |
| 10.9306 d | 33.51 | 5.99 | 5.698 | 119 | residue |
| 12.13458 d | 38.74 | 4.85 | 5.635 | 105 | alias (inconsistent depths: χ²/dof 1.7) |
| 57.48217 d | 77.1 | 5.66 | 5.607 | 22 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

