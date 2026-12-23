# Kepler-2001

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26488618 | 5 | 2 min | 81,421 | 2460368 to 2460584 |
| Kepler | kplr012061969 | 22 | 29 min, 59 s | 437,097 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 34.2 ppt. ZTF g: 19.11 d in 1 of 9 seasons (not reliable), rms beyond its errors 12.26 mmag (an upper bound).

## Kepler-2001 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 1158 | folded (SNR 10.9) | — | 0.01204 +0.00120 −0.00118 | 86.73 +2.28 −2.70 | 0.330 +0.256 −0.231 | 5.70 +0.29 −0.26 | 1.386 +0.108 −0.163 | 145 +30 −27 | ok, 386 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1238 transits folded at one period: T0 2455693.79997 ± 0.00158, P 1.0900161 ± 0.00000408 d, 131 ppm in the fold.

Kepler fit: 386 of 1156 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.361 +0.200 −0.193 g/cm³, every a/R★ from it): Rp/R★ 0.01379 +0.00493 −0.00399, i 81.17 +4.66 −1.48°, b 0.813 +0.128 −0.425, a/R★ 5.29 +0.14 −0.15.

**Velocities:** no velocities.

![Kepler-2001 b folded, Kepler](figures/Kepler-2001_b_kepler_fold.svg)

## Kepler-2001 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.42) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | part by part | — | 0.02703 +0.00063 −0.00062 | 89.79 +0.14 −0.22 | 0.109 +0.112 −0.072 | 29.41 +0.55 −0.68 | 3.726 +0.064 −0.062 | 731 +35 −33 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2455044.47851 ± null, P 14.0973725 ± 0.000974 d, 378 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.361 +0.200 −0.193 g/cm³, every a/R★ from it): Rp/R★ 0.02761 +0.00072 −0.00076, i 89.78 +0.16 −0.22°, b 0.112 +0.113 −0.081, a/R★ 29.17 +0.80 −0.82.

**Velocities:** no velocities.

![Kepler-2001 c folded, Kepler](figures/Kepler-2001_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-2001 b, Kepler-2001 c subtracted; 80,982 points over 216.64 d, white noise 43980 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.42283 d | 26370 | 5.95 | 7.344 | 2 | candidate (single event: one transit carries 91% of the SNR²) |
| 73.50639 d | 22850 | 7.26 | 7.101 | 2 | alias (single event: one transit carries 92% of the SNR²) |
| 5.50467 d | 5938 | 3.33 | 5.763 | 19 | candidate |
| 7.703083 d | 13950 | 0.688 | 5.522 | 16 | candidate |
| 0.6724859 d | 4780 | 0.511 | 5.411 | 169 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-2001 b, Kepler-2001 c subtracted; 436,067 points over 1459.45 d, white noise 684.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.09719 d | 385.3 | 5.14 | 15.37 | 88 | residue (inconsistent depths: χ²/dof 3.6) |
| 42.28296 d | 531.8 | 4.72 | 11.6 | 28 | residue (inconsistent depths: χ²/dof 7.8; secondary eclipse at phase 0.334, 64% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 28.18924 d | 471.9 | 3.74 | 11.49 | 45 | residue (inconsistent depths: χ²/dof 5.7; secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 9.8): a companion that bright is a star (eclipsing binary)) |
| 70.48575 d | 567.6 | 5.66 | 10.69 | 18 | alias (inconsistent depths: χ²/dof 4.0) |
| 7.048668 d | 179.3 | 5.1 | 10.2 | 180 | residue (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 11.5σ; odd/even depths differ by 11.0σ (387 and -0 ppm): an eclipsing binary at 14.0973 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-2001 b, Kepler-2001 c subtracted; 427,749 points over 5612.17 d, white noise 751.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.89905 d | 483 | 3.65 | 6.342 | 13 | residue (one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (749 and 272 ppm): an eclipsing binary at 191.7981 d?) |
| 38.15337 d | 390 | 2.1 | 6.257 | 35 | residue (one transit deviates (epoch 36, 3.8σ; another planet's transit or a gap's edge?)) |
| 1.155751 d | 61.46 | 2.63 | 6.115 | 1091 | residue (inconsistent depths: χ²/dof 1.3) |
| 76.38116 d | 381.5 | 4.15 | 5.849 | 14 | residue |
| 2.311532 d | 84.08 | 2.59 | 5.844 | 542 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

