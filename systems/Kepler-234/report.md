# Kepler-234

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137318075 | 1 | 2 min | 17,079 | 2460313 to 2460340 |
| Kepler | kplr003342970 | 20 | 29 min, 59 s | 274,624 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 44.41 ppt. ZTF r: 2.122 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-234 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 462 | folded (SNR 55.7) | — | 0.02634 +0.00055 −0.00054 | 87.85 +1.38 −1.37 | 0.265 +0.143 −0.169 | 6.98 +0.25 −0.33 | 2.938 +0.062 −0.046 | 694 +29 −28 | ok, 230 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 504 transits folded at one period: T0 2455694.46691 ± 0.0026, P 2.7115038 ± 0.0000168 d, 700 ppm in the fold.

Kepler fit: 230 of 459 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.871 +0.071 −0.101 g/cm³, every a/R★ from it): Rp/R★ 0.02667 +0.00074 −0.00074, i 88.27 +1.21 −1.39°, b 0.210 +0.158 −0.145, a/R★ 6.97 +0.18 −0.28.

**Velocities:** no velocities.

![Kepler-234 b folded, Kepler](figures/Kepler-234_b_kepler_fold.svg)

## Kepler-234 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 43.3) | — | 0.02824 +0.00053 −0.00056 | 88.88 +0.72 −0.72 | 0.262 +0.150 −0.167 | 13.43 +0.45 −0.70 | 4.071 +0.067 −0.063 | 797 +30 −31 | ok, 168 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 191 transits folded at one period: T0 2455690.96232 ± 0.00351, P 7.2120354 ± 0.00006 d, 775 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.871 +0.071 −0.101 g/cm³, every a/R★ from it): Rp/R★ 0.02754 +0.00075 −0.00073, i 88.91 +0.65 −0.62°, b 0.256 +0.131 −0.148, a/R★ 13.38 +0.35 −0.54.

**Velocities:** no velocities.

![Kepler-234 c folded, Kepler](figures/Kepler-234_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-234 b, Kepler-234 c subtracted; 16,971 points over 26.6623 d, white noise 43380 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7589259 d | 17320 | 0.313 | 5.674 | 30 | candidate |
| 0.607029 d | 18770 | 0.208 | 5.633 | 38 | candidate |
| 1.824794 d | 16420 | 0.701 | 5.365 | 14 | alias |
| 1.203777 d | 15400 | 0.441 | 5.009 | 21 | candidate |
| 2.928139 d | 19490 | 0.696 | 4.899 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-234 b, Kepler-234 c subtracted; 273,925 points over 1459.45 d, white noise 621.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.923851 d | 214.8 | 0.536 | 6.053 | 37 | alias |
| 66.4528 d | 355.6 | 3.29 | 6.002 | 18 | alias |
| 3.3576 d | 150.1 | 0.792 | 5.531 | 43 | alias |
| 0.8269151 d | 109 | 0.349 | 5.405 | 181 | alias |
| 0.6156179 d | 94.29 | 0.345 | 5.391 | 247 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-234 b, Kepler-234 c subtracted; 290,971 points over 5375.01 d, white noise 622.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.923852 d | 214.8 | 0.536 | 6.059 | 43 | alias |
| 3.357603 d | 144.3 | 0.859 | 5.542 | 50 | alias |
| 5.489119 d | 159.6 | 1.14 | 5.541 | 91 | alias |
| 20.60262 d | 171.3 | 3.55 | 5.35 | 62 | alias |
| 10.82737 d | 195.6 | 1.38 | 5.325 | 95 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

