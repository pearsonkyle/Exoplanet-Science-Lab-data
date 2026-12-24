# Kepler-1869

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63368895 | 9 | 2 min | 162,864 | 2458711 to 2460559 |
| Kepler | kplr007202957 | 21 | 29 min, 59 s | 454,826 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 7.825 d in 5 of 9 sectors; 5-95 % range 2.596 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **7.825 d** (TESS).

## Kepler-1869 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 138 | folded (SNR 17.5) | — | 0.00957 +0.00031 −0.00030 | 89.30 +0.46 −0.46 | 0.220 +0.139 −0.145 | 17.81 +0.56 −0.58 | 3.423 +0.112 −0.104 | 92 +6 −6 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 152 transits folded at one period: T0 2455671.58596 ± 0.00238, P 8.1673842 ± 0.0000469 d, 93.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.592 +0.158 −0.145 g/cm³, every a/R★ from it): Rp/R★ 0.00853 +0.00059 −0.00058, i 89.09 +0.61 −0.57°, b 0.285 +0.175 −0.188, a/R★ 17.77 +0.57 −0.56.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 227.4 m/s, mass < 2.152 M Jup (95%), e held.

![Kepler-1869 b folded, Kepler](figures/Kepler-1869_b_kepler_fold.svg)

## Kepler-1869 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 135 | not recovered (fold SNR 1.81) | — | — | — | — | — | — | — | not run |
| Kepler | 640 | folded (SNR 32) | — | 0.00686 +0.00018 −0.00019 | 88.17 +1.26 −1.28 | 0.202 +0.135 −0.138 | 6.32 +0.17 −0.19 | 2.044 +0.048 −0.054 | 47 +2 −3 | ok, 327 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 697 transits folded at one period: T0 2455672.36434 ± 0.00155, P 1.7168417 ± 0.00000642 d, 50.1 ppm in the fold.

Kepler fit: 327 of 654 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.592 +0.158 −0.145 g/cm³, every a/R★ from it): Rp/R★ 0.00647 +0.00040 −0.00044, i 87.66 +1.52 −1.66°, b 0.258 +0.177 −0.169, a/R★ 6.28 +0.20 −0.20.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 242.6 m/s, mass < 1.415 M Jup (95%), e held.

![Kepler-1869 c folded, Kepler](figures/Kepler-1869_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1869 b, Kepler-1869 c subtracted; 162,248 points over 1847.84 d, white noise 882.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.45982 d | 1324 | 3.16 | 12.74 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 23, -4.8σ; another planet's transit or a gap's edge?)) |
| 70.62058 d | 1113 | 3.14 | 12.59 | 3 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 10, -7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (2028 and 603 ppm): an eclipsing binary at 141.2412 d?) |
| 66.15213 d | 1265 | 2.89 | 12.14 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 24, 5.5σ; another planet's transit or a gap's edge?)) |
| 77.99043 d | 855.5 | 3.14 | 11.97 | 4 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 33.2; odd/even depths differ by 6.0σ; odd/even depths differ by 5.5σ (1120 and 235 ppm): an eclipsing binary at 155.9809 d?) |
| 66.84925 d | 1239 | 2.89 | 11.78 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 24, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1869 b, Kepler-1869 c subtracted; 453,266 points over 1437.39 d, white noise 32.75 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.07. Listed: 98.97458 d (291.6 ppm, SNR 18.13, 11 transits); 54.75145 d (157 ppm, SNR 14.15, 21 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.97458 d | 291.6 | 2.9 | 18.13 | 11 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 87.2; odd/even depths differ by 11.1σ; odd/even depths differ by 11.5σ (409 and 32 ppm): an eclipsing binary at 197.9492 d?) |
| 89.84835 d | 168.1 | 8.11 | 16.41 | 14 | residue (inconsistent depths: χ²/dof 29.6; odd/even depths differ by 6.8σ; odd/even depths differ by 7.0σ (100 and 244 ppm): an eclipsing binary at 179.6967 d?) |
| 65.98829 d | 186.3 | 3.26 | 16.23 | 19 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 48.6; odd/even transits offset by 39.7 min (3.5σ): an eccentric eclipsing binary at 131.9766 d?) |
| 92.6567 d | 225.4 | 3.36 | 15.78 | 12 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 83.4; odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (149 and 310 ppm): an eclipsing binary at 185.3134 d?) |
| 54.75145 d | 157 | 3.33 | 14.15 | 21 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 51.9; odd/even depths differ by 8.3σ; odd/even depths differ by 8.1σ (60 and 239 ppm): an eclipsing binary at 109.5029 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1869 b, Kepler-1869 c subtracted; 615,531 points over 5605.67 d, white noise 34.69 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.39. Listed: 98.98024 d (286.9 ppm, SNR 19.55, 13 transits); 89.84886 d (168.9 ppm, SNR 17.52, 18 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.98024 d | 286.9 | 2.9 | 19.55 | 13 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 82.0; odd/even depths differ by 12.4σ; odd/even depths differ by 12.6σ (417 and 33 ppm): an eclipsing binary at 197.9605 d?) |
| 65.99156 d | 193.7 | 2.96 | 17.68 | 23 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 46.4; odd/even transits offset by 40.6 min (5.8σ): an eccentric eclipsing binary at 131.9831 d?) |
| 89.84886 d | 168.9 | 8.11 | 17.52 | 18 | threshold (inconsistent depths: χ²/dof 25.3; odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (100 and 244 ppm): an eclipsing binary at 179.6977 d?; secondary eclipse at phase 0.152, 45% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 92.65659 d | 217.9 | 3.65 | 16.9 | 13 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 90.2; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (143 and 297 ppm): an eclipsing binary at 185.3132 d?) |
| 54.75118 d | 156.5 | 3.33 | 15.33 | 26 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 49.4; odd/even depths differ by 9.1σ; odd/even depths differ by 8.8σ (61 and 241 ppm): an eclipsing binary at 109.5024 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

