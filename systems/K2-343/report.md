# K2-343

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197246627 | 4 | 2 min | 62,534 | 2459500 to 2460286 |
| K2 | ktwo212072539 | 3 | 29 min, 59 s | 188,840 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 14.85 ppt. ZTF g: 10.2 d in 1 of 13 seasons (not reliable), rms beyond its errors 13.37 mmag (an upper bound). ZTF r: 6.857 d in 1 of 15 seasons (not reliable), rms beyond its errors 5.764 mmag (an upper bound).

## K2-343 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 4.74) | — | — | — | — | — | — | — | not run |
| K2 | 67 | folded (SNR 18) | — | 0.03433 +0.00104 −0.00103 | 88.54 +0.79 −0.57 | 0.347 +0.114 −0.183 | 13.66 +0.52 −0.63 | 1.522 +0.036 −0.038 | 1178 +73 −70 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.74; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 76 transits folded at one period: T0 2457721.05621 ± 0.00122, P 2.7871808 ± 0.0000101 d, 1140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (K2; one stellar density, 5.087 +0.634 −0.519 g/cm³, every a/R★ from it): Rp/R★ 0.03781 +0.00123 −0.00134, i 89.45 +0.38 −0.53°, b 0.122 +0.115 −0.084, a/R★ 12.78 +0.51 −0.45.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 30390 m/s, mass < 154.7 M Jup (95%), e held.

![K2-343 b folded, K2](figures/K2-343_b_k2_fold.svg)

## K2-343 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| K2 | 26 | folded (SNR 18) | — | 0.04424 +0.00118 −0.00121 | 89.57 +0.29 −0.33 | 0.196 +0.144 −0.135 | 26.26 +0.82 −0.87 | 2.270 +0.064 −0.058 | 1957 +105 −106 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 28 transits folded at one period: T0 2457720.39745 ± 0.00186, P 7.6770004 ± 0.0000425 d, 1780 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (K2; one stellar density, 5.087 +0.634 −0.519 g/cm³, every a/R★ from it): Rp/R★ 0.04462 +0.00109 −0.00128, i 89.22 +0.38 −0.26°, b 0.344 +0.101 −0.161, a/R★ 25.12 +1.00 −0.89.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 16980 m/s, mass < 117.4 M Jup (95%), e held.

![K2-343 c folded, K2](figures/K2-343_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-343 b, K2-343 c subtracted; 62,320 points over 785.185 d, white noise 16010 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.358256 d | 4625 | 0.731 | 6.094 | 26 | candidate |
| 10.83124 d | 4794 | 2 | 6.054 | 9 | candidate |
| 27.40575 d | 10070 | 1.47 | 5.851 | 3 | alias |
| 28.3462 d | 6200 | 3.23 | 5.643 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 5.934864 d | 5161 | 0.863 | 5.44 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-343 b, K2-343 c subtracted; 188,073 points over 1162.53 d, white noise 2282 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.29. Listed: 55.68754 d (5768 ppm, SNR 26.13, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.68754 d | 5768 | 3.08 | 26.13 | 3 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, -9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.1σ; odd/even depths differ by 10.2σ (6889 and 1288 ppm): an eclipsing binary at 111.3751 d?) |
| 80.01476 d | 5590 | 2.95 | 20.89 | 3 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, -9.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (6960 and 3960 ppm): an eclipsing binary at 160.0295 d?) |
| 78.02568 d | 3765 | 5.07 | 20.58 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 14, 5.8σ; another planet's transit or a gap's edge?)) |
| 48.08538 d | 5592 | 2.27 | 19.97 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 23, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 9.3σ (2925 and 8123 ppm): an eclipsing binary at 96.1708 d?) |
| 44.75194 d | 3229 | 2.43 | 17.48 | 5 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 63.0; odd/even depths differ by 8.0σ; odd/even depths differ by 8.0σ (2070 and 5110 ppm): an eclipsing binary at 89.5039 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-343 b, K2-343 c subtracted; 250,393 points over 3145.71 d, white noise 15600 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.7. Listed: 55.68798 d (5948 ppm, SNR 45.57, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.68798 d | 5948 | 2.93 | 45.57 | 4 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, -15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.4σ; odd/even depths differ by 18.4σ (7045 and 1285 ppm): an eclipsing binary at 111.3760 d?; secondary eclipse at phase 0.895, 68% of the transit's depth (SNR 25.5): a companion that bright is a star (eclipsing binary)) |
| 80.01365 d | 5653 | 2.93 | 36.2 | 4 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 154.6; odd/even depths differ by 9.0σ; odd/even depths differ by 9.4σ (6911 and 3989 ppm): an eclipsing binary at 160.0273 d?) |
| 44.74512 d | 3793 | 2.05 | 29.93 | 6 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 138.9; odd/even depths differ by 11.9σ; odd/even depths differ by 11.8σ (2494 and 5506 ppm): an eclipsing binary at 89.4902 d?) |
| 42.894 d | 3286 | 2.92 | 26.42 | 6 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 212.4) |
| 100.007 d | 4280 | 2.94 | 26.34 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 22.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.2σ; odd/even depths differ by 29.1σ (533 and 10220 ppm): an eclipsing binary at 200.0140 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

