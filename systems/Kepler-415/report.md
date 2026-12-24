# Kepler-415

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138365520 | 8 | 2 min | 148,143 | 2459391 to 2460559 |
| Kepler | kplr003554031 | 12 | 29 min, 59 s | 140,933 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 61.21 ppt. ZTF g: 7.328 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-415 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 188 | folded (SNR 14.2) | — | 0.02116 +0.00086 −0.00088 | 89.37 +0.43 −0.61 | 0.165 +0.153 −0.113 | 14.97 +0.55 −0.62 | 2.129 +0.093 −0.081 | 448 +37 −36 | ok, 187 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455804.09470 ± 0.00184, P 4.1763556 ± 0.0000215 d, 451 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.902 +0.594 −0.516 g/cm³, every a/R★ from it): Rp/R★ 0.02206 +0.00101 −0.00098, i 89.26 +0.47 −0.59°, b 0.194 +0.159 −0.122, a/R★ 15.32 +0.74 −0.71.

**Velocities:** no velocities.

![Kepler-415 b folded, Kepler](figures/Kepler-415_b_kepler_fold.svg)

## Kepler-415 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 24.8) | — | 0.03245 +0.00107 −0.00108 | 89.15 +0.48 −0.33 | 0.380 +0.126 −0.206 | 25.61 +1.40 −1.36 | 2.489 +0.080 −0.078 | 1053 +70 −69 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455805.61413 ± 0.00209, P 8.7079347 ± 0.0000509 d, 1080 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.902 +0.594 −0.516 g/cm³, every a/R★ from it): Rp/R★ 0.03270 +0.00106 −0.00117, i 89.01 +0.38 −0.28°, b 0.430 +0.100 −0.158, a/R★ 25.01 +1.21 −1.16.

**Velocities:** no velocities.

![Kepler-415 c folded, Kepler](figures/Kepler-415_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-415 b, Kepler-415 c subtracted; 147,610 points over 1168.55 d, white noise 63050 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.27789 d | 37070 | 4.99 | 9.17 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 77.9759 d | 35740 | 4.99 | 8.812 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 86.61597 d | 34370 | 4.59 | 8.638 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 57.74398 d | 34370 | 4.59 | 8.638 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 43.30799 d | 34370 | 4.59 | 8.638 | 2 | alias (single event: one transit carries 86% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-415 b, Kepler-415 c subtracted; 140,517 points over 1238.54 d, white noise 825.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.67. Listed: 14.86228 d (628.6 ppm, SNR 11.7, 50 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.86228 d | 628.6 | 2.75 | 11.7 | 50 | threshold |
| 29.72461 d | 629.8 | 2.99 | 8.867 | 25 | alias (secondary eclipse at phase 0.500, 90% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 7.430966 d | 312.2 | 2.61 | 8.023 | 101 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 7.8σ; odd/even depths differ by 7.3σ (50 and 618 ppm): an eclipsing binary at 14.8619 d?) |
| 59.45328 d | 754.8 | 3.07 | 7.132 | 12 | alias |
| 48.52993 d | 476.3 | 3.53 | 5.616 | 15 | candidate (one transit deviates (epoch 18, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-415 b, Kepler-415 c subtracted; 288,142 points over 5373.79 d, white noise 931.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.38. Listed: 14.86232 d (604.1 ppm, SNR 11.85, 65 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.86232 d | 604.1 | 3.03 | 11.85 | 65 | threshold |
| 29.72455 d | 632.2 | 3 | 8.883 | 32 | alias |
| 89.93859 d | 1045 | 1.38 | 5.928 | 9 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 11, 4.0σ; another planet's transit or a gap's edge?)) |
| 54.29075 d | 339.8 | 7.36 | 5.787 | 19 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 19, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.6σ (563 and 144 ppm): an eclipsing binary at 108.5815 d?) |
| 72.1173 d | 661.5 | 2.37 | 5.031 | 13 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 14, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

