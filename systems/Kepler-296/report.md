# Kepler-296

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243271945 | 8 | 2 min | 130,847 | 2459391 to 2460559 |
| Kepler | kplr011497958 | 16 | 29 min, 59 s | 187,495 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 26.01 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 12.35 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 1.368 mmag (an upper bound).

## Kepler-296 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 101 | folded (SNR 14.8) | — | 0.02597 +0.00158 −0.00142 | 88.95 +0.49 −0.42 | 0.657 +0.122 −0.250 | 35.93 +6.57 −5.73 | 1.819 +0.137 −0.112 | 675 +85 −72 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455692.04705 ± 0.00145, P 10.8643211 ± 0.0000373 d, 634 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 8.340 +1.298 −1.253 g/cm³, every a/R★ from it): Rp/R★ 0.02640 +0.00197 −0.00252, i 88.86 +0.22 −0.06°, b 0.720 +0.087 −0.140, a/R★ 37.34 +1.84 −1.97 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-296 b folded, Kepler](figures/Kepler-296_b_kepler_fold.svg)

## Kepler-296 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 36.5) | — | 0.03354 +0.00109 −0.00096 | 89.01 +0.70 −0.76 | 0.395 +0.215 −0.272 | 22.78 +1.75 −2.94 | 1.872 +0.047 −0.053 | 1125 +74 −63 | ok, 175 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 198 transits folded at one period: T0 2455693.28718 ± 0.00159, P 5.8416339 ± 0.000022 d, 1110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 8.340 +1.298 −1.253 g/cm³, every a/R★ from it): Rp/R★ 0.03355 +0.00055 −0.00125, i 89.74 +0.23 −0.60°, b 0.111 +0.242 −0.098, a/R★ 24.69 +1.22 −1.30 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-296 c folded, Kepler](figures/Kepler-296_c_kepler_fold.svg)

## Kepler-296 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 29.1) | — | 0.03555 +0.00123 −0.00098 | 89.55 +0.29 −0.32 | 0.412 +0.200 −0.250 | 52.10 +4.23 −6.93 | 2.766 +0.085 −0.067 | 1264 +89 −69 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455701.10869 ± 0.00247, P 19.8502323 ± 0.000116 d, 1240 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 8.340 +1.298 −1.253 g/cm³, every a/R★ from it): Rp/R★ 0.03542 +0.00042 −0.00097, i 89.79 +0.07 −0.21°, b 0.202 +0.183 −0.073, a/R★ 55.80 +2.76 −2.95 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-296 d folded, Kepler](figures/Kepler-296_d_kepler_fold.svg)

## Kepler-296 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 12.3) | — | 0.02651 +0.00142 −0.00148 | 89.63 +0.24 −0.22 | 0.485 +0.193 −0.292 | 75.11 +9.25 −10.03 | 3.123 +0.197 −0.203 | 703 +77 −76 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455686.02296 ± 0.00243, P 34.1419485 ± 0.000197 d, 666 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 8.340 +1.298 −1.253 g/cm³, every a/R★ from it): Rp/R★ 0.02640 +0.00042 −0.00130, i 89.76 +0.07 −0.12°, b 0.346 +0.145 −0.107, a/R★ 80.10 +3.96 −4.23 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-296 e folded, Kepler](figures/Kepler-296_e_kepler_fold.svg)

## Kepler-296 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.99) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 10.2) | — | 0.02812 +0.00171 −0.00163 | 89.74 +0.16 −0.14 | 0.539 +0.164 −0.297 | 116.06 +15.79 −17.88 | 3.647 +0.233 −0.192 | 791 +99 −89 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455692.30508 ± 0.0035, P 63.3354764 ± 0.000526 d, 719 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 8.340 +1.298 −1.253 g/cm³, every a/R★ from it): Rp/R★ 0.02760 +0.00145 −0.00078, i 89.77 +0.07 −0.06°, b 0.506 +0.096 −0.177, a/R★ 120.94 +5.97 −6.39 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-296 f folded, Kepler](figures/Kepler-296_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-296 b, Kepler-296 c, Kepler-296 d, Kepler-296 e, Kepler-296 f subtracted; 130,242 points over 1168.55 d, white noise 27850 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.98547 d | 21050 | 1.11 | 6.966 | 3 | candidate |
| 84.15934 d | 21400 | 1.11 | 6.793 | 3 | candidate |
| 24.74607 d | 11250 | 1.04 | 5.991 | 9 | candidate |
| 20.52631 d | 15790 | 0.535 | 5.87 | 9 | unstable |
| 15.14868 d | 8272 | 1.36 | 5.629 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-296 b, Kepler-296 c, Kepler-296 d, Kepler-296 e, Kepler-296 f subtracted; 187,095 points over 1459.45 d, white noise 641.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.73291 d | 562.6 | 3.05 | 7.135 | 15 | threshold (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 13, 6.6σ; another planet's transit or a gap's edge?)) |
| 24.27985 d | 521.7 | 0.866 | 6.225 | 4 | alias |
| 0.5368265 d | 174.5 | 0.167 | 5.99 | 178 | alias |
| 2.058445 d | 155.4 | 0.699 | 5.56 | 47 | candidate |
| 3.372168 d | 308.8 | 0.327 | 5.535 | 28 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-296 b, Kepler-296 c, Kepler-296 d, Kepler-296 e, Kepler-296 f subtracted; 317,389 points over 5594.69 d, white noise 672.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.73127 d | 499.3 | 3.9 | 7.319 | 17 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 13, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.5σ (789 and 313 ppm): an eclipsing binary at 143.4625 d?) |
| 61.27739 d | 788.8 | 0.999 | 6.627 | 4 | alias |
| 48.53784 d | 711.6 | 1 | 6.489 | 5 | alias |
| 99.13976 d | 491 | 4.2 | 6.472 | 13 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 9, 7.4σ; another planet's transit or a gap's edge?)) |
| 76.78183 d | 574.2 | 2.34 | 6.231 | 15 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

