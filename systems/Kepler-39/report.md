# Kepler-39

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272836943 | 4 | 2 min | 70,606 | 2460313 to 2460559 |
| Kepler | kplr009478990 | 20 | 29 min, 59 s | 403,772 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 12.54 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.228 mmag (an upper bound).

## Kepler-39 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 6.75 | 0.09828 +0.00385 −0.00419 | 89.72 +0.20 −0.30 | 0.121 +0.122 −0.085 | 27.56 +0.82 −0.84 | 5.684 +0.162 −0.170 | 9659 +773 −806 | ok, 2 windows |
| Kepler | 52 | 52 | 0.999 | 0.08806 +0.00035 −0.00037 | 89.22 +0.15 −0.10 | 0.306 +0.034 −0.054 | 25.32 +0.39 −0.28 | 5.944 +0.013 −0.012 | 7755 +63 −65 | ok, 52 windows |

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 54 times over 15.2 yr; T0 2455731.735932 ± 0.000192, P 21.08719095 ± 9.4e-6 d; χ²ᵣ 4.345, scatter 3.017 min (median error 1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 225 ± 413 ms/yr (ΔBIC 2.697).

![O − C of Kepler-39 b](figures/Kepler-39_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 52 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.08801 +0.00035 −0.00034, i 89.25 +0.14 −0.14°, P 21.087190891 d (+4.1e-6 −4.2e-6), not converged. Each mission alone: Kepler 0.0880604 ± 0.000363, TESS 0.0982827 ± 0.00402 (2.53σ apart).

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 8396 m/s, mass < 135.1 M Jup (95%), e held. The catalogue: K 1257 m/s, 20.1 M Jup, e 0.112.

**Long baseline:** 54 times over 15.24 yr (Kepler 52, TESS 2): dP/dt 225 ± 415 ms/yr (ΔBIC 3.696). No flag.

![All published times of Kepler-39 b](figures/Kepler-39_b_baseline.svg)

![Kepler-39 b folded, TESS](figures/Kepler-39_b_tess_fold.svg)

![Kepler-39 b folded, Kepler](figures/Kepler-39_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-39 b subtracted; 70,249 points over 246.344 d, white noise 11880 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5989704 d | 838.2 | 4.35 | 7.72 | 167 | threshold |
| 1.19813 d | 1057 | 3.85 | 6.449 | 83 | alias |
| 2.987264 d | 1727 | 3.38 | 6.086 | 33 | candidate |
| 53.92912 d | 6370 | 2.67 | 5.821 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 10.57776 d | 7406 | 0.541 | 5.661 | 9 | alias (one transit deviates (epoch 3, 3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-39 b subtracted; 402,585 points over 1459.45 d, white noise 224.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.385285 d | 77.08 | 16 | 8.774 | 248 | candidate (inconsistent depths: χ²/dof 1.5) |
| 1.528524 d | 40.9 | 12 | 6.789 | 712 | alias (inconsistent depths: χ²/dof 1.5) |
| 1.478512 d | 35.16 | 14.5 | 6.577 | 742 | alias (inconsistent depths: χ²/dof 1.7) |
| 77.00355 d | 219.9 | 19.5 | 6.211 | 13 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 13, 7.1σ; another planet's transit or a gap's edge?)) |
| 4.55546 d | 52.22 | 17.7 | 6.17 | 241 | candidate (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-39 b subtracted; 472,993 points over 5594.7 d, white noise 226.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.385029 d | 92.78 | 6.51 | 7.183 | 270 | variability |
| 1.528381 d | 53.75 | 4.62 | 6.551 | 763 | variability |
| 77.00847 d | 228.6 | 16.9 | 6.048 | 15 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 13, 6.9σ; another planet's transit or a gap's edge?)) |
| 4.428778 d | 76.24 | 6.53 | 5.886 | 267 | variability |
| 1.457625 d | 45.15 | 4.05 | 5.531 | 803 | variability (inconsistent depths: χ²/dof 1.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

