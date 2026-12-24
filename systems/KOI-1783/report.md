# KOI-1783

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159051209 | 12 | 2 min, 10 min | 129,936 | 2458683 to 2460559 |
| Kepler | kplr010005758 | 16 | 29 min, 59 s | 113,176 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 9.725 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 16.07 d in 1 of 11 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## KOI-1783.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.6) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 2.06 | 0.07312 +0.00154 −0.00185 | 89.45 +0.01 −0.01 | 0.919 +0.006 −0.008 | 95.65 +1.61 −1.75 | 5.955 +0.081 −0.087 | 5346 +228 −267 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.6; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.3 yr; T0 2455674.674134 ± 0.001190, P 134.47861938 ± 4.4e-4 d; χ²ᵣ 6.447, scatter 4.076 min (median error 2.06 min). Flags: excess scatter.

Period change (not significant): 54380 ± 69600 ms/yr (ΔBIC -1.858).

![O − C of KOI-1783.01](figures/KOI-1783.01_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.973 +0.044 −0.044 g/cm³, every a/R★ from it): Rp/R★ 0.07530 +0.00087 −0.00117, i 89.47 +0.01 −0.01°, b 0.905 +0.007 −0.006, a/R★ 97.61 +1.47 −1.49.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 5662 m/s, mass < 163.4 M Jup (95%), e held.

![KOI-1783.01 folded, Kepler](figures/KOI-1783.01_kepler_fold.svg)

## KOI-1783.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 4 | 5.82 | 0.04286 +0.00107 −0.00101 | 89.70 +0.02 −0.02 | 0.829 +0.016 −0.018 | 159.21 +6.74 −5.84 | 8.624 +0.161 −0.168 | 1837 +93 −86 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.1 yr; T0 2455317.892257 ± 0.017300, P 284.06331289 ± 1.2e-2 d; χ²ᵣ 62.87, scatter 33.12 min (median error 5.82 min). No flag.

![O − C of KOI-1783.02](figures/KOI-1783.02_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.973 +0.044 −0.044 g/cm³, every a/R★ from it): Rp/R★ 0.04267 +0.00061 −0.00061, i 89.71 +0.01 −0.01°, b 0.826 +0.011 −0.010, a/R★ 160.69 +2.42 −2.46.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 19800 m/s, mass < 1034 M Jup (95%), e held.

![KOI-1783.02 folded, Kepler](figures/KOI-1783.02_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-1783.01, KOI-1783.02 subtracted; 129,276 points over 1875.85 d, white noise 8806 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.31482 d | 6694 | 4.01 | 6.98 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 98.41838 d | 4680 | 3.69 | 5.868 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 7, 4.0σ; another planet's transit or a gap's edge?)) |
| 72.72658 d | 4573 | 4.37 | 5.835 | 3 | alias |
| 63.33119 d | 5553 | 1.74 | 5.768 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 65.68732 d | 4169 | 3.11 | 5.764 | 4 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 10, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-1783.01, KOI-1783.02 subtracted; 112,765 points over 1459.45 d, white noise 169.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.161134 d | 42.58 | 0.515 | 5.515 | 16 | alias |
| 5.792646 d | 34.03 | 2.14 | 5.506 | 216 | alias |
| 34.34062 d | 93.3 | 1.65 | 5.34 | 35 | alias |
| 1.671695 d | 35.85 | 0.49 | 5.192 | 22 | candidate |
| 3.578827 d | 39.79 | 0.843 | 5.126 | 11 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-1783.01, KOI-1783.02 subtracted; 242,041 points over 5594.69 d, white noise 173.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 20.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.69311 d | 711.4 | 2.51 | 30.44 | 17 | residue (inconsistent depths: χ²/dof 155.3; odd/even depths differ by 6.3σ; odd/even depths differ by 5.6σ (876 and 611 ppm): an eclipsing binary at 189.3862 d?; odd/even transits offset by -15.5 min (8.4σ): an eccentric eclipsing binary at 189.3862 d?) |
| 71.02484 d | 496.5 | 3.56 | 28.66 | 21 | residue (inconsistent depths: χ²/dof 112.3; odd/even depths differ by 27.4σ; odd/even depths differ by 29.5σ (36 and 1056 ppm): an eclipsing binary at 142.0497 d?) |
| 56.81468 d | 464.7 | 2.32 | 24.67 | 28 | residue (inconsistent depths: χ²/dof 105.5; odd/even depths differ by 5.4σ; odd/even depths differ by 4.9σ (383 and 566 ppm): an eclipsing binary at 113.6294 d?; odd/even transits offset by 19.1 min (14.3σ): an eccentric eclipsing binary at 113.6294 d?) |
| 63.1345 d | 1130 | 0.446 | 24.07 | 5 | residue |
| 47.34636 d | 367.3 | 2.65 | 22.35 | 31 | residue (inconsistent depths: χ²/dof 97.3; odd/even depths differ by 20.6σ; odd/even depths differ by 20.5σ (694 and 21 ppm): an eclipsing binary at 94.6927 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

