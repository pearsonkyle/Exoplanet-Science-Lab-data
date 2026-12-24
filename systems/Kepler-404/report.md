# Kepler-404

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158268972 | 3 | 2 min | 46,061 | 2460480 to 2460559 |
| Kepler | kplr009008737 | 19 | 29 min, 59 s | 201,195 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 20.46 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-404 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 11.7) | — | 0.01237 +0.00054 −0.00058 | 89.72 +0.20 −0.29 | 0.120 +0.124 −0.085 | 24.42 +0.98 −0.85 | 3.694 +0.146 −0.165 | 153 +14 −14 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455692.37666 ± 0.00465, P 11.8323116 ± 0.00013 d, 145 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.139 +0.303 −0.184 g/cm³, every a/R★ from it): Rp/R★ 0.01255 +0.00084 −0.00087, i 89.56 +0.32 −0.49°, b 0.192 +0.230 −0.139, a/R★ 25.11 +1.13 −0.74. Kepler-404 c: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-404 b folded, Kepler](figures/Kepler-404_b_kepler_fold.svg)

## Kepler-404 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 8.85) | — | 0.49238 +0.22950 −0.27925 | 87.17 +0.53 −0.47 | 1.471 +0.234 −0.283 | 29.59 +1.07 −1.13 | 0.930 +0.091 −0.078 | 242438 +278665 −197013 | ok, 86 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 93 transits folded at one period: T0 2455692.97072 ± 0.00151, P 14.7515499 ± 0.0000529 d, 255 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.139 +0.303 −0.184 g/cm³, every a/R★ from it): Rp/R★ 0.43762 +0.24992 −0.22335, i 87.21 +0.46 −0.51°, b 1.418 +0.251 −0.227, a/R★ 29.09 +1.31 −0.86. Kepler-404 c: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-404 c folded, Kepler](figures/Kepler-404_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-404 b, Kepler-404 c subtracted; 45,805 points over 79.3178 d, white noise 20890 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.88931 d | 13360 | 1.6 | 6.801 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, -3.2σ; another planet's transit or a gap's edge?)) |
| 29.65669 d | 10930 | 2.43 | 6.641 | 3 | alias (single event: one transit carries 70% of the SNR²) |
| 22.55063 d | 11980 | 1.33 | 6.315 | 4 | alias (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (5903 and 18053 ppm): an eclipsing binary at 45.1013 d?) |
| 16.35279 d | 11420 | 1.98 | 6.077 | 3 | candidate (single event: one transit carries 78% of the SNR²) |
| 11.27567 d | 7909 | 1.85 | 5.999 | 6 | unstable (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-404 b, Kepler-404 c subtracted; 200,464 points over 1459.46 d, white noise 370.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.83764 d | 202 | 2.36 | 10.37 | 103 | residue (inconsistent depths: χ²/dof 2.8) |
| 35.51443 d | 230.6 | 3.27 | 7.947 | 33 | residue (inconsistent depths: χ²/dof 3.7) |
| 23.6751 d | 199.9 | 2.63 | 7.729 | 52 | residue (inconsistent depths: χ²/dof 2.8; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (117 and 273 ppm): an eclipsing binary at 47.3502 d?; secondary eclipse at phase 0.500, 93% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 82.85712 d | 370.8 | 2.66 | 7.691 | 15 | threshold (one transit deviates (epoch 10, 4.5σ; another planet's transit or a gap's edge?)) |
| 47.35053 d | 299.8 | 2.21 | 7.68 | 28 | residue (inconsistent depths: χ²/dof 3.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-404 b, Kepler-404 c subtracted; 246,391 points over 5594.69 d, white noise 375.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.83756 d | 206.9 | 2.36 | 10.83 | 109 | residue (inconsistent depths: χ²/dof 2.8) |
| 35.51466 d | 228.3 | 3.55 | 8.413 | 35 | residue (inconsistent depths: χ²/dof 4.0) |
| 82.85616 d | 362.7 | 2.89 | 8.109 | 16 | alias (one transit deviates (epoch 10, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 23.6765 d | 155.6 | 4.14 | 7.786 | 55 | residue (inconsistent depths: χ²/dof 3.9) |
| 47.35145 d | 309.7 | 1.96 | 7.609 | 30 | residue (inconsistent depths: χ²/dof 2.9) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

