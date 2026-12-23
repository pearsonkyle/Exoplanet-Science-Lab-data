# Kepler-108

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271164755 | 8 | 30 min, 10 min, 2 min | 82,152 | 2458683 to 2460559 |
| Kepler | kplr009471974 | 25 | 29 min, 59 s | 629,587 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.64 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 27.18 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 86.25 mmag (an upper bound).

## Kepler-108 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 6.41) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 24 | 2.38 | 0.03933 +0.00031 −0.00029 | 88.53 +0.09 −0.09 | 0.666 +0.023 −0.024 | 25.88 +0.72 −0.70 | 11.591 +0.048 −0.047 | 1547 +25 −23 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.41; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 8 windows (the model integrates over the longer exposure).

**All missions on one line:** 24 times over 3.9 yr; T0 2455712.670444 ± 0.000567, P 49.18394535 ± 6.2e-5 d; χ²ᵣ 2.666, scatter 4.41 min (median error 2.38 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3180 ± 10700 ms/yr (ΔBIC 2.942).

![O − C of Kepler-108 b](figures/Kepler-108_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.129 +0.010 −0.008 g/cm³, every a/R★ from it): Rp/R★ 0.03942 +0.00026 −0.00029, i 88.48 +0.09 −0.08°, b 0.677 +0.018 −0.022, a/R★ 25.48 +0.66 −0.56.

**Velocities:** no velocities.

![Kepler-108 b folded, Kepler](figures/Kepler-108_b_kepler_fold.svg)

## Kepler-108 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 4.01 | 0.03426 +0.00047 −0.00050 | 89.32 +0.05 −0.05 | 0.766 +0.023 −0.027 | 64.83 +3.06 −2.76 | 15.585 +0.121 −0.132 | 1174 +32 −34 | ok, 6 windows |

**All missions on one line:** 6 times over 3.1 yr; T0 2455526.320409 ± 0.001770, P 190.32105864 ± 1.0e-3 d; χ²ᵣ 2.243, scatter 4.66 min (median error 4.01 min). No flag.

![O − C of Kepler-108 c](figures/Kepler-108_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.129 +0.010 −0.008 g/cm³, every a/R★ from it): Rp/R★ 0.03438 +0.00030 −0.00028, i 89.28 +0.03 −0.03°, b 0.789 +0.011 −0.013, a/R★ 62.80 +1.64 −1.39.

**Velocities:** no velocities.

![Kepler-108 c folded, Kepler](figures/Kepler-108_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-108 b, Kepler-108 c subtracted; 81,753 points over 1875.84 d, white noise 4118 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.98404 d | 1924 | 8.3 | 6.862 | 6 | residue |
| 69.35527 d | 5031 | 3.59 | 6.707 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 74.06986 d | 3736 | 4.24 | 6.695 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 43.58318 d | 2785 | 5 | 6.625 | 5 | alias |
| 71.64621 d | 4745 | 5.44 | 6.556 | 2 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-108 b, Kepler-108 c subtracted; 627,788 points over 1459.45 d, white noise 98.78 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.314577 d | 20.53 | 1.85 | 6.343 | 346 | candidate |
| 26.91875 d | 44.04 | 3.27 | 6.33 | 46 | candidate |
| 41.35064 d | 41.74 | 6.31 | 6.24 | 26 | unstable (one transit deviates (epoch 25, 5.8σ; another planet's transit or a gap's edge?)) |
| 2.581334 d | 8.509 | 8.72 | 6.195 | 455 | alias |
| 0.5654451 d | 8.2 | 1.87 | 6.178 | 2033 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-108 b, Kepler-108 c subtracted; 709,541 points over 5594.69 d, white noise 276 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.50487 d | 83.68 | 3.04 | 6.298 | 17 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 11, 10.0σ; another planet's transit or a gap's edge?)) |
| 41.35053 d | 41.69 | 6.4 | 6.264 | 31 | unstable (one transit deviates (epoch 25, 6.1σ; another planet's transit or a gap's edge?)) |
| 53.52944 d | 35.57 | 10.1 | 6.164 | 25 | unstable |
| 29.08115 d | 33.97 | 5.69 | 5.786 | 46 | alias |
| 30.70771 d | 23.84 | 11.6 | 5.76 | 45 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

