# Kepler-179

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268057162 | 6 | 2 min | 103,645 | 2460313 to 2460584 |
| Kepler | kplr010554999 | 16 | 29 min, 59 s | 142,552 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 15.23 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 11.99 d in 2 of 5 seasons (not reliable), rms beyond its errors 5.741 mmag (an upper bound).

## Kepler-179 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.17) | — | — | — | — | — | — | — | not run |
| Kepler | 390 | folded (SNR 40.3) | — | 0.01892 +0.00041 −0.00043 | 87.57 +0.73 −0.61 | 0.416 +0.085 −0.113 | 9.82 +0.40 −0.38 | 1.981 +0.037 −0.032 | 358 +16 −16 | ok, 386 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 422 transits folded at one period: T0 2455693.54259 ± 0.00168, P 2.7359021 ± 0.0000109 d, 356 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.357 +0.245 −0.241 g/cm³, every a/R★ from it): Rp/R★ 0.01823 +0.00076 −0.00064, i 87.79 +1.13 −0.77°, b 0.377 +0.121 −0.192, a/R★ 9.77 +0.33 −0.35.

**Velocities:** no useful velocities.

![Kepler-179 b folded, Kepler](figures/Kepler-179_b_kepler_fold.svg)

## Kepler-179 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 46.6) | — | 0.02760 +0.00050 −0.00048 | 87.35 +0.17 −0.17 | 0.793 +0.021 −0.026 | 17.15 +0.66 −0.65 | 1.864 +0.058 −0.050 | 762 +28 −26 | ok, 172 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455691.83929 ± 0.0016, P 6.4001471 ± 0.0000243 d, 639 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.357 +0.245 −0.241 g/cm³, every a/R★ from it): Rp/R★ 0.02753 +0.00048 −0.00046, i 87.37 +0.15 −0.17°, b 0.793 +0.022 −0.025, a/R★ 17.22 +0.58 −0.61.

**Velocities:** no useful velocities.

![Kepler-179 c folded, Kepler](figures/Kepler-179_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-179 b, Kepler-179 c subtracted; 103,076 points over 271.472 d, white noise 17420 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.6485 d | 4338 | 2.48 | 6.12 | 9 | candidate |
| 6.899696 d | 4435 | 0.897 | 5.398 | 20 | unstable |
| 13.90797 d | 5004 | 1.25 | 5.364 | 11 | candidate |
| 31.85451 d | 6101 | 2.1 | 5.31 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 0.8533723 d | 1947 | 0.52 | 5.29 | 173 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-179 b, Kepler-179 c subtracted; 142,133 points over 1459.45 d, white noise 302.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.99912 d | 256.9 | 2.1 | 6.009 | 15 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 9, 7.1σ; another planet's transit or a gap's edge?)) |
| 83.74224 d | 199.3 | 3.69 | 5.48 | 12 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.7σ (338 and 72 ppm): an eclipsing binary at 167.4845 d?) |
| 69.91152 d | 181.8 | 2.95 | 5.307 | 17 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 8.0σ; another planet's transit or a gap's edge?)) |
| 62.37428 d | 133.8 | 4.69 | 5.115 | 18 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 9.5σ; another planet's transit or a gap's edge?)) |
| 50.68568 d | 205.8 | 1.44 | 4.871 | 22 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 12, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-179 b, Kepler-179 c subtracted; 245,263 points over 5619.82 d, white noise 306.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.7179 d | 217.6 | 2.01 | 6.157 | 25 | alias |
| 65.99905 d | 257.2 | 2.1 | 6.015 | 17 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 9, 7.1σ; another planet's transit or a gap's edge?)) |
| 39.76847 d | 269 | 1.04 | 5.231 | 8 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 15, 4.0σ; another planet's transit or a gap's edge?)) |
| 31.79608 d | 98.94 | 4.6 | 5.19 | 38 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 19, 9.6σ; another planet's transit or a gap's edge?)) |
| 53.23019 d | 168.5 | 2.48 | 4.956 | 23 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

