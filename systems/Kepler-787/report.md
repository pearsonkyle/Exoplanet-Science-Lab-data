# Kepler-787

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137318289 | 1 | 2 min | 17,069 | 2460313 to 2460340 |
| Kepler | kplr003444588 | 22 | 29 min, 59 s | 456,863 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 54.94 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-787 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 4.76) | — | — | — | — | — | — | — | not run |
| Kepler | 1370 | folded (SNR 21.2) | — | 0.01820 +0.00081 −0.00076 | 87.46 +1.64 −2.14 | 0.225 +0.181 −0.145 | 5.06 +0.18 −0.17 | 1.394 +0.050 −0.087 | 331 +30 −27 | ok, 454 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1468 transits folded at one period: T0 2455694.59710 ± 0.00113, P 0.9283135 ± 0.00000249 d, 295 ppm in the fold.

Kepler fit: 454 of 1362 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-787 b folded, Kepler](figures/Kepler-787_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-787 b subtracted; 16,959 points over 26.6623 d, white noise 44820 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 2.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6170107 d | 11950 | 3.8 | 8.238 | 40 | threshold |
| 1.234972 d | 15640 | 2.84 | 7.471 | 19 | alias |
| 3.70885 d | 21360 | 2.18 | 6.347 | 7 | alias |
| 4.94518 d | 26790 | 1.68 | 5.752 | 5 | alias |
| 3.085936 d | 17960 | 2.65 | 5.348 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-787 b subtracted; 455,991 points over 1459.45 d, white noise 817.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6241841 d | 190.4 | 0.143 | 5.445 | 446 | alias |
| 0.7703671 d | 119 | 0.435 | 5.387 | 362 | candidate |
| 0.8028544 d | 102.5 | 0.605 | 5.352 | 350 | alias |
| 1.164547 d | 114.8 | 0.671 | 5.216 | 242 | candidate |
| 1.821132 d | 131 | 0.785 | 5.163 | 152 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-787 b subtracted; 473,102 points over 5375.01 d, white noise 821.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.664 d | 525.8 | 1.32 | 6.071 | 26 | candidate (odd/even transits offset by -28.6 min (4.0σ): an eccentric eclipsing binary at 71.3280 d?) |
| 6.153598 d | 170.4 | 1.42 | 4.961 | 193 | alias |
| 5.536968 d | 238.8 | 0.479 | 4.219 | 55 | alias |
| 1.855885 d | 90.2 | 0.952 | 3.887 | 166 |  |
| 3.082433 d | 69.29 | 2.23 | 3.584 | 424 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

