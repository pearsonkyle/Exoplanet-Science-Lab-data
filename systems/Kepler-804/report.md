# Kepler-804

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275573295 | 10 | 30 min, 10 min, 2 min | 90,107 | 2458683 to 2460559 |
| Kepler | kplr008628758 | 18 | 29 min, 59 s | 239,798 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.705 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 8.275 d in 2 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-804 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 43.1) | — | 0.01626 +0.00030 −0.00029 | 89.43 +0.36 −0.33 | 0.230 +0.122 −0.144 | 23.15 +0.58 −0.78 | 4.684 +0.067 −0.068 | 264 +10 −9 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455689.93084 ± 0.00415, P 14.3745781 ± 0.000142 d, 261 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.136 +0.091 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.01621 +0.00035 −0.00034, i 89.41 +0.38 −0.32°, b 0.238 +0.119 −0.150, a/R★ 23.15 +0.60 −0.78.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 8791 m/s, mass < 111.2 M Jup (95%), e held.

![Kepler-804 b folded, Kepler](figures/Kepler-804_b_kepler_fold.svg)

## Kepler-804 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 14.3) | — | 0.00901 +0.00033 −0.00032 | 89.40 +0.39 −0.50 | 0.182 +0.146 −0.119 | 17.42 +0.57 −0.51 | 4.153 +0.154 −0.139 | 81 +6 −6 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 132 transits folded at one period: T0 2455698.70587 ± 0.00356, P 9.6519269 ± 0.0000817 d, 75.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.136 +0.091 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.01026 +0.00069 −0.00074, i 87.92 +0.38 −0.29°, b 0.645 +0.083 −0.117, a/R★ 17.75 +0.46 −0.60.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 6289 m/s, mass < 69.3 M Jup (95%), e held.

![Kepler-804 c folded, Kepler](figures/Kepler-804_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-804 b, Kepler-804 c subtracted; 89,670 points over 1875.84 d, white noise 5620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.55846 d | 30090 | 0.456 | 13.31 | 1 |  (1 transit with data) |
| 95.2031 d | 11160 | 2.19 | 9.428 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 92.75406 d | 10490 | 1.86 | 8.867 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 90.5914 d | 11190 | 1.44 | 8.824 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 85.18193 d | 8737 | 2.02 | 8.77 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 13, -3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-804 b, Kepler-804 c subtracted; 238,888 points over 1459.46 d, white noise 156.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.0102 d | 66.54 | 4.43 | 5.776 | 25 | candidate |
| 2.121075 d | 39.67 | 0.526 | 5.618 | 61 | alias |
| 6.374083 d | 38.85 | 1.58 | 5.518 | 180 | alias |
| 3.236192 d | 36.98 | 0.831 | 5.314 | 38 | alias |
| 3.867269 d | 38.63 | 0.881 | 5.287 | 32 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-804 b, Kepler-804 c subtracted; 328,624 points over 5594.69 d, white noise 162.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.9585 d | 112.4 | 2.92 | 5.677 | 14 | candidate |
| 66.01369 d | 128.6 | 1.24 | 5.154 | 14 | candidate |
| 53.28159 d | 101.3 | 1.52 | 4.931 | 27 | candidate |
| 92.3649 d | 103.1 | 2.86 | 4.79 | 15 | candidate |
| 32.89116 d | 52.71 | 2.84 | 4.501 | 45 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

