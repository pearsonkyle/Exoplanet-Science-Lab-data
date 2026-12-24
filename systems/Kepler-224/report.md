# Kepler-224

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159642189 | 3 | 2 min | 46,623 | 2460480 to 2460559 |
| Kepler | kplr010271806 | 21 | 29 min, 59 s | 459,174 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 27.42 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 5.179 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-224 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 360 | folded (SNR 20.4) | — | 0.01814 +0.00074 −0.00069 | 89.04 +0.65 −0.71 | 0.194 +0.140 −0.130 | 11.59 +0.39 −0.37 | 2.050 +0.070 −0.067 | 329 +27 −25 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 379 transits folded at one period: T0 2455695.52287 ± 0.00199, P 3.1329545 ± 0.0000148 d, 326 ppm in the fold.

Kepler fit: 180 of 359 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.006 +0.242 −0.275 g/cm³, every a/R★ from it): Rp/R★ 0.02015 +0.00157 −0.00173, i 88.77 +0.88 −1.00°, b 0.248 +0.200 −0.176, a/R★ 11.60 +0.30 −0.36.

**Velocities:** no velocities.

![Kepler-224 b folded, Kepler](figures/Kepler-224_b_kepler_fold.svg)

## Kepler-224 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 187 | folded (SNR 60.1) | — | 0.03443 +0.00054 −0.00051 | 89.55 +0.30 −0.41 | 0.138 +0.121 −0.092 | 17.52 +0.32 −0.37 | 2.637 +0.035 −0.033 | 1185 +38 −35 | ok, 184 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 202 transits folded at one period: T0 2455695.94085 ± 0.00228, P 5.9249984 ± 0.000032 d, 1270 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 48 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.006 +0.242 −0.275 g/cm³, every a/R★ from it): Rp/R★ 0.03541 +0.00079 −0.00083, i 89.47 +0.35 −0.44°, b 0.163 +0.130 −0.108, a/R★ 17.73 +0.46 −0.56.

**Velocities:** no velocities.

![Kepler-224 c folded, Kepler](figures/Kepler-224_c_kepler_fold.svg)

## Kepler-224 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 36) | — | 0.03185 +0.00063 −0.00071 | 89.31 +0.35 −0.27 | 0.336 +0.109 −0.168 | 27.96 +1.15 −1.17 | 3.023 +0.052 −0.050 | 1015 +41 −45 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 108 transits folded at one period: T0 2455693.67557 ± 0.00264, P 11.3493821 ± 0.000071 d, 983 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.006 +0.242 −0.275 g/cm³, every a/R★ from it): Rp/R★ 0.03263 +0.00088 −0.00090, i 89.08 +0.16 −0.15°, b 0.438 +0.061 −0.072, a/R★ 27.35 +0.72 −0.86.

**Velocities:** no velocities.

![Kepler-224 d folded, Kepler](figures/Kepler-224_d_kepler_fold.svg)

## Kepler-224 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | folded (SNR 16) | — | 0.03153 +0.00139 −0.00136 | 88.69 +0.07 −0.07 | 0.883 +0.013 −0.019 | 38.67 +1.63 −1.50 | 1.971 +0.079 −0.072 | 994 +90 −84 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455701.72355 ± 0.00148, P 18.6436301 ± 0.0000653 d, 724 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.006 +0.242 −0.275 g/cm³, every a/R★ from it): Rp/R★ 0.02783 +0.00159 −0.00165, i 88.68 +0.05 −0.06°, b 0.877 +0.017 −0.018, a/R★ 38.08 +1.00 −1.20.

**Velocities:** no velocities.

![Kepler-224 e folded, Kepler](figures/Kepler-224_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-224 b, Kepler-224 c, Kepler-224 d, Kepler-224 e subtracted; 46,360 points over 79.3182 d, white noise 30130 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.26174 d | 20960 | 0.656 | 5.55 | 4 | unstable (single event: one transit carries 56% of the SNR²) |
| 2.099337 d | 5560 | 1.24 | 5.332 | 32 | alias |
| 2.774035 d | 10240 | 0.44 | 5.098 | 24 | candidate |
| 2.727603 d | 11610 | 0.327 | 5.049 | 25 | candidate |
| 2.611057 d | 10230 | 0.391 | 4.99 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-224 b, Kepler-224 c, Kepler-224 d, Kepler-224 e subtracted; 458,041 points over 1459.46 d, white noise 521.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.15866 d | 654.4 | 1.46 | 7.356 | 16 | threshold |
| 16.92274 d | 259.4 | 1.86 | 6.239 | 63 | alias |
| 4.683942 d | 101 | 3 | 6.003 | 243 | alias |
| 1.392469 d | 97.46 | 0.916 | 5.822 | 207 | alias (inconsistent depths: χ²/dof 1.7) |
| 0.7522002 d | 46.25 | 2.09 | 5.629 | 1468 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-224 b, Kepler-224 c, Kepler-224 d, Kepler-224 e subtracted; 504,537 points over 5594.69 d, white noise 578.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.15853 d | 655.9 | 1.45 | 7.485 | 16 | candidate |
| 96.47707 d | 772.6 | 1.53 | 7.144 | 12 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 8, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.0σ (308 and 1199 ppm): an eclipsing binary at 192.9541 d?) |
| 22.80257 d | 279 | 2.23 | 6.646 | 55 | alias (inconsistent depths: χ²/dof 2.9) |
| 14.08675 d | 324.6 | 1.07 | 6.502 | 36 | alias (one transit deviates (epoch 55, 6.5σ; another planet's transit or a gap's edge?)) |
| 16.92284 d | 250.7 | 2.03 | 6.399 | 68 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

