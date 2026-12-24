# Kepler-146

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138569990 | 8 | 2 min | 147,436 | 2459391 to 2460559 |
| Kepler | kplr003656121 | 18 | 29 min, 59 s | 299,847 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 9.684 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 4.327 mmag (an upper bound). ZTF r: 22.17 d in 1 of 1 seasons (not reliable), rms beyond its errors 8.406 mmag (an upper bound).

## Kepler-146 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.37) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 33 | 6.64 | 0.02894 +0.00036 −0.00040 | 89.33 +0.12 −0.11 | 0.487 +0.055 −0.071 | 41.36 +1.54 −1.51 | 5.220 +0.048 −0.048 | 837 +21 −23 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 33 times over 3.9 yr; T0 2455598.921562 ± 0.000859, P 31.15882156 ± 7.2e-5 d; χ²ᵣ 1.304, scatter 9.646 min (median error 6.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): -465 ± 11500 ms/yr (ΔBIC 3.494).

![O − C of Kepler-146 b](figures/Kepler-146_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.372 +0.169 −0.142 g/cm³, every a/R★ from it): Rp/R★ 0.02885 +0.00039 −0.00040, i 89.33 +0.12 −0.10°, b 0.483 +0.057 −0.070, a/R★ 41.29 +1.63 −1.47.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 12070 m/s, mass < 221.1 M Jup (95%), e held.

![Kepler-146 b folded, Kepler](figures/Kepler-146_b_kepler_fold.svg)

## Kepler-146 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 10 | 12.3 | 0.02540 +0.00060 −0.00058 | 89.52 +0.05 −0.04 | 0.632 +0.037 −0.050 | 75.04 +2.67 −2.55 | 6.329 +0.150 −0.152 | 645 +31 −29 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.2 yr; T0 2455494.070971 ± 0.005280, P 76.73375898 ± 1.4e-3 d; χ²ᵣ 3.849, scatter 35.68 min (median error 12.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -123300 ± 238000 ms/yr (ΔBIC 1.266).

![O − C of Kepler-146 c](figures/Kepler-146_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.372 +0.169 −0.142 g/cm³, every a/R★ from it): Rp/R★ 0.02543 +0.00056 −0.00055, i 89.52 +0.05 −0.04°, b 0.633 +0.036 −0.047, a/R★ 75.30 +2.98 −2.68.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 15430 m/s, mass < 419.2 M Jup (95%), e held.

![Kepler-146 c folded, Kepler](figures/Kepler-146_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-146 b, Kepler-146 c subtracted; 146,865 points over 1168.55 d, white noise 10640 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.27512 d | 2494 | 1.94 | 6.484 | 18 | candidate |
| 69.16434 d | 9962 | 1.27 | 6.452 | 2 | unstable (single event: one transit carries 56% of the SNR²) |
| 44.26518 d | 9930 | 1.27 | 6.433 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 58.98886 d | 6354 | 2.91 | 6.266 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 86.21375 d | 5857 | 2.08 | 6.202 | 3 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-146 b, Kepler-146 c subtracted; 298,916 points over 1459.46 d, white noise 198.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.65493 d | 253.2 | 2.9 | 8.343 | 9 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?)) |
| 69.39168 d | 200 | 2.03 | 6.606 | 13 | unstable (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 9, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (323 and 127 ppm): an eclipsing binary at 138.7834 d?) |
| 26.02031 d | 84.37 | 3.17 | 5.993 | 40 | alias |
| 3.794334 d | 52.34 | 1.21 | 5.915 | 150 | alias |
| 7.588689 d | 70.81 | 1.14 | 5.591 | 60 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-146 b, Kepler-146 c subtracted; 445,905 points over 5594.69 d, white noise 202.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.65518 d | 261.1 | 2.78 | 8.353 | 12 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 47.56369 d | 104.3 | 3.87 | 6.186 | 27 | candidate (single event: one transit carries 53% of the SNR²) |
| 24.55777 d | 91.04 | 2.47 | 5.813 | 50 | alias |
| 45.57679 d | 95.86 | 3.52 | 5.651 | 27 | candidate |
| 49.28074 d | 124.4 | 2.61 | 5.636 | 24 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 1, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

