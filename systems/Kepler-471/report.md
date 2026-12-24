# Kepler-471

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268604331 | 9 | 30 min, 2 min | 132,081 | 2458683 to 2460559 |
| Kepler | kplr007778437 | 18 | 29 min, 59 s | 341,854 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 10.87 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-471 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | folded (SNR 25.4) | — | 0.07546 +0.00197 −0.00187 | 87.64 +1.46 −1.24 | 0.340 +0.146 −0.203 | 8.24 +0.37 −0.55 | 4.763 +0.105 −0.088 | 5694 +301 −279 | ok, 47 windows |
| Kepler | 206 | 205 | 0.956 | 0.07631 +0.00021 −0.00024 | 87.13 +0.20 −0.18 | 0.412 +0.022 −0.024 | 8.24 +0.09 −0.08 | 4.642 +0.007 −0.008 | 5824 +32 −36 | ok, not converged, 205 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459619.38350 ± 0.0039, P 5.0142499 ± 0.0000361 d, 5400 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 42 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 205 times over 4.0 yr; T0 2455718.309473 ± 0.000052, P 5.01423483 ± 6.2e-7 d; χ²ᵣ 1.401, scatter 1.152 min (median error 0.956 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 18.44 ± 108 ms/yr (ΔBIC 5.282).

![O − C of Kepler-471 b](figures/Kepler-471_b_oc.svg)

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 26570 m/s, mass < 337 M Jup (95%), e held.

**Long baseline:** 219 times over 15.31 yr (Kepler 205, TESS 14): dP/dt -10.89 ± 37.7 ms/yr (ΔBIC 5.306). No flag.

![All published times of Kepler-471 b](figures/Kepler-471_b_baseline.svg)

![Kepler-471 b folded, TESS](figures/Kepler-471_b_tess_fold.svg)

![Kepler-471 b folded, Kepler](figures/Kepler-471_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-471 b subtracted; 131,580 points over 1875.84 d, white noise 11230 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.45673 d | 3212 | 9.85 | 6.943 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 61.63782 d | 3212 | 9.85 | 6.943 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 46.22836 d | 3212 | 9.85 | 6.943 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 42.69336 d | 3619 | 4.59 | 6.532 | 6 | candidate |
| 36.9876 d | 2457 | 10.5 | 6.126 | 5 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 30, -3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-471 b subtracted; 340,780 points over 1459.45 d, white noise 197.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.014226 d | 182.8 | 0.511 | 7.633 | 42 | residue |
| 1.103248 d | 28.83 | 11.2 | 7.397 | 1011 | threshold |
| 1.065032 d | 25.23 | 12.6 | 6.979 | 1046 | alias |
| 0.9478779 d | 22.79 | 12.4 | 6.655 | 1175 | alias |
| 2.273784 d | 28.61 | 18.8 | 6.621 | 496 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-471 b subtracted; 472,447 points over 5594.7 d, white noise 204.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.17767 d | 118 | 7.66 | 6.5 | 68 | alias |
| 99.30883 d | 231.5 | 8.49 | 6.227 | 14 | candidate |
| 16.06905 d | 92.17 | 9.25 | 5.992 | 82 | alias |
| 81.85145 d | 213 | 8.12 | 5.933 | 19 | alias |
| 96.32742 d | 242.3 | 7.22 | 5.721 | 12 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

