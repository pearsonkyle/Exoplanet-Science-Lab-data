# Kepler-155

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298969755 | 9 | 2 min | 142,736 | 2459391 to 2460559 |
| Kepler | kplr012302530 | 16 | 29 min, 59 s | 154,827 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 9.644 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-155 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 5.18) | — | — | — | — | — | — | — | not run |
| Kepler | 205 | 175 | 7.03 | 0.03086 +0.00053 −0.00054 | 87.94 +0.25 −0.24 | 0.590 +0.045 −0.051 | 16.37 +0.65 −0.61 | 2.341 +0.035 −0.033 | 952 +33 −33 | ok, 175 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 175 times over 3.9 yr; T0 2455648.366204 ± 0.000383, P 5.93118986 ± 5.5e-6 d; χ²ᵣ 1.14, scatter 8.002 min (median error 7.03 min). No flag.

No period stands out in the O − C.

Period change (not significant): -694.6 ± 893 ms/yr (ΔBIC 4.474).

![O − C of Kepler-155 b](figures/Kepler-155_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.382 +0.268 −0.255 g/cm³, every a/R★ from it): Rp/R★ 0.03061 +0.00061 −0.00063, i 88.03 +0.23 −0.25°, b 0.567 +0.048 −0.051, a/R★ 16.42 +0.59 −0.61.

**Transits and velocities in one fit** (12 velocities: Gaia RVS, 12): the sets are too coarse for this planet: K < 14740 m/s, mass < 106.6 M Jup (95%), e held.

![Kepler-155 b folded, Kepler](figures/Kepler-155_b_kepler_fold.svg)

## Kepler-155 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | 23 | 6.93 | 0.03548 +0.00085 −0.00078 | 89.30 +0.04 −0.04 | 0.861 +0.015 −0.015 | 70.45 +2.57 −2.69 | 3.281 +0.078 −0.068 | 1259 +61 −55 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 23 times over 3.6 yr; T0 2455701.121832 ± 0.001150, P 52.66166840 ± 1.5e-4 d; χ²ᵣ 1.308, scatter 8.115 min (median error 6.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -19170 ± 26900 ms/yr (ΔBIC 2.469).

![O − C of Kepler-155 c](figures/Kepler-155_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.382 +0.268 −0.255 g/cm³, every a/R★ from it): Rp/R★ 0.03582 +0.00081 −0.00082, i 89.30 +0.04 −0.04°, b 0.858 +0.015 −0.015, a/R★ 70.42 +2.54 −2.61.

**Transits and velocities in one fit** (12 velocities: Gaia RVS, 12): the sets are too coarse for this planet: K < 13550 m/s, mass < 222.9 M Jup (95%), e held.

![Kepler-155 c folded, Kepler](figures/Kepler-155_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-155 b, Kepler-155 c subtracted; 142,017 points over 1168.55 d, white noise 10280 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Listed: 75.59063 d (13570 ppm, SNR 8.905, 3 transits); 77.12881 d (6874 ppm, SNR 8.634, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.59063 d | 13570 | 0.6 | 8.905 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 53.99331 d | 13570 | 0.6 | 8.901 | 3 | residue (single event: one transit carries 65% of the SNR²) |
| 77.12881 d | 6874 | 3.94 | 8.634 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 90.97784 d | 9279 | 1.55 | 7.319 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 78.58528 d | 8570 | 1.85 | 7.294 | 2 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-155 b, Kepler-155 c subtracted; 154,374 points over 1426.42 d, white noise 263 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.42671 d | 258.1 | 1.55 | 7.034 | 21 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 15, 7.4σ; another planet's transit or a gap's edge?)) |
| 84.86915 d | 195 | 3.41 | 6.503 | 14 | alias (one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?)) |
| 4.87895 d | 109.5 | 0.496 | 5.908 | 14 | alias |
| 1.51557 d | 48.92 | 0.702 | 5.639 | 45 | alias |
| 0.7868342 d | 66.65 | 0.196 | 5.625 | 85 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-155 b, Kepler-155 c subtracted; 296,391 points over 5594.69 d, white noise 277 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.86943 d | 193.9 | 3.4 | 6.47 | 17 | alias |
| 57.14311 d | 213.4 | 1.55 | 6.008 | 25 | alias |
| 59.68583 d | 199 | 1.64 | 5.723 | 25 | alias (one transit deviates (epoch 2, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (99 and 309 ppm): an eclipsing binary at 119.3717 d?) |
| 43.68864 d | 228.1 | 0.807 | 5.62 | 6 | candidate |
| 58.52631 d | 145.4 | 2.77 | 5.122 | 24 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 16, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

