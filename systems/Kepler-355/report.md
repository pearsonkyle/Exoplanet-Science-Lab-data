# Kepler-355

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279915745 | 2 | 2 min | 29,953 | 2460480 to 2460533 |
| Kepler | kplr007265298 | 19 | 29 min, 59 s | 427,274 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 24.37 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 6.465 mmag (an upper bound). ZTF r: 15.25 d in 1 of 2 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-355 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 10.4) | — | 0.01173 +0.00063 −0.00062 | 88.49 +0.74 −0.49 | 0.435 +0.121 −0.205 | 16.40 +0.73 −0.78 | 4.676 +0.297 −0.251 | 137 +15 −14 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455802.09351 ± 0.00467, P 11.0318166 ± 0.000144 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.687 +0.080 −0.093 g/cm³, every a/R★ from it): Rp/R★ 0.01347 +0.00192 −0.00139, i 88.25 +1.14 −0.96°, b 0.501 +0.272 −0.328, a/R★ 16.41 +0.61 −0.77.

**Velocities:** no velocities.

![Kepler-355 b folded, Kepler](figures/Kepler-355_b_kepler_fold.svg)

## Kepler-355 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 25.3) | — | 0.02033 +0.00052 −0.00052 | 89.39 +0.35 −0.28 | 0.309 +0.122 −0.174 | 28.92 +1.05 −1.28 | 6.617 +0.128 −0.128 | 413 +21 −21 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455805.09870 ± 0.00562, P 25.7629121 ± 0.000405 d, 409 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 10 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.687 +0.080 −0.093 g/cm³, every a/R★ from it): Rp/R★ 0.02024 +0.00064 −0.00063, i 89.39 +0.37 −0.30°, b 0.307 +0.132 −0.185, a/R★ 28.89 +1.07 −1.36.

**Velocities:** no velocities.

![Kepler-355 c folded, Kepler](figures/Kepler-355_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-355 b, Kepler-355 c subtracted; 29,753 points over 53.2488 d, white noise 22050 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.50977 d | 10110 | 4.29 | 7.669 | 3 | candidate (single event: one transit carries 82% of the SNR²) |
| 13.18654 d | 9115 | 4.7 | 7.226 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 3.2σ; another planet's transit or a gap's edge?)) |
| 12.5101 d | 6789 | 5.44 | 6.604 | 5 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 4, 3.9σ; another planet's transit or a gap's edge?)) |
| 8.998271 d | 5562 | 5.28 | 6.197 | 5 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 5, 4.7σ; another planet's transit or a gap's edge?)) |
| 5.50481 d | 4777 | 5.07 | 6.196 | 8 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 9, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-355 b, Kepler-355 c subtracted; 426,177 points over 1238.54 d, white noise 354.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.928869 d | 206.8 | 0.346 | 6.604 | 54 | candidate |
| 7.460806 d | 136.5 | 0.892 | 5.644 | 35 | candidate |
| 3.988333 d | 103.8 | 0.787 | 5.628 | 69 | candidate |
| 7.70466 d | 128 | 0.978 | 5.607 | 35 | alias (odd/even depths differ by 3.7σ (215 and 45 ppm): an eclipsing binary at 15.4093 d?) |
| 2.331704 d | 70.18 | 0.954 | 5.473 | 116 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-355 b, Kepler-355 c subtracted; 456,106 points over 5347.72 d, white noise 358 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.66826 d | 181.1 | 2.53 | 5.355 | 25 | candidate |
| 77.27371 d | 181.4 | 4.22 | 5.07 | 15 | residue |
| 53.27223 d | 115.7 | 6.37 | 4.855 | 21 | alias |
| 30.33849 d | 96.48 | 4.5 | 4.347 | 35 | alias |
| 32.2885 d | 147.1 | 1.86 | 4.313 | 33 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

