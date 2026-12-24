# Kepler-513

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48503953 | 12 | 30 min, 2 min | 148,791 | 2458683 to 2460559 |
| Kepler | kplr011802615 | 18 | 29 min, 59 s | 295,372 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 4.32 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-513 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 34 | 8.93 | 0.02010 +0.00030 −0.00031 | 89.32 +0.14 −0.12 | 0.455 +0.063 −0.080 | 38.18 +1.43 −1.34 | 5.268 +0.067 −0.053 | 404 +12 −12 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 4.0 yr; T0 2455646.456861 ± 0.001120, P 28.86238717 ± 7.6e-5 d; χ²ᵣ 1.219, scatter 19.73 min (median error 8.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5930 ± 12200 ms/yr (ΔBIC 3.237).

![O − C of Kepler-513 b](figures/Kepler-513_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1307 m/s, mass < 20.35 M Jup (95%), e held.

![Kepler-513 b folded, Kepler](figures/Kepler-513_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-513 b subtracted; 148,018 points over 1875.84 d, white noise 4395 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.48513 d | 3431 | 2.29 | 8.147 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 92.04905 d | 3013 | 2.7 | 8.038 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 43.2424 d | 3537 | 1.36 | 7.813 | 4 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 37, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ) |
| 72.44946 d | 1950 | 3.21 | 7.746 | 5 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 7.8; odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (814 and 2993 ppm): an eclipsing binary at 144.8989 d?) |
| 94.08414 d | 3298 | 3.21 | 7.445 | 2 | alias (single event: one transit carries 85% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-513 b subtracted; 294,631 points over 1470.42 d, white noise 119 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.9383 d | 136.4 | 2.07 | 6.719 | 10 | alias (one transit deviates (epoch 5, 3.4σ; another planet's transit or a gap's edge?)) |
| 7.010096 d | 56.32 | 0.64 | 5.743 | 25 | candidate |
| 4.620994 d | 35.74 | 0.939 | 5.516 | 39 | alias |
| 15.12024 d | 43.47 | 2.02 | 5.423 | 65 | alias |
| 5.562918 d | 26.98 | 1.84 | 5.246 | 173 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-513 b subtracted; 442,776 points over 5605.67 d, white noise 567 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.53736 d | 86 | 1.94 | 5.634 | 22 | alias (one transit deviates (epoch 21, 4.3σ; another planet's transit or a gap's edge?)) |
| 54.87449 d | 49.93 | 4.66 | 5.169 | 24 | alias |
| 59.63541 d | 77.55 | 2.3 | 5.046 | 19 | alias |
| 66.33405 d | 61.39 | 3.31 | 4.692 | 18 | alias (single event: one transit carries 66% of the SNR²) |
| 32.57071 d | 54.53 | 1.8 | 4.398 | 37 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

