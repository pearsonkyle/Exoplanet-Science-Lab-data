# Kepler-38

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158316612 | 9 | 2 min | 158,557 | 2458683 to 2460533 |
| Kepler | kplr006762829 | 22 | 29 min, 59 s | 446,261 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 10.84 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-38 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-38 b subtracted; 157,924 points over 1849.78 d, white noise 10040 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.8. Listed: 18.79524 d (21120 ppm, SNR 70.79, 12 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.79524 d | 21120 | 8.63 | 70.79 | 12 | threshold (one transit deviates (epoch 39, -3.2σ; another planet's transit or a gap's edge?)) |
| 37.59076 d | 21840 | 8.55 | 53.57 | 7 | alias (secondary eclipse at phase 0.501, 87% of the transit's depth (SNR 43.1): a companion that bright is a star (eclipsing binary)) |
| 9.397623 d | 10490 | 9.14 | 52.93 | 24 | alias (inconsistent depths: χ²/dof 98.1; odd/even depths differ by 47.1σ; odd/even depths differ by 47.1σ (20500 and 1798 ppm): an eclipsing binary at 18.7952 d?) |
| 75.18242 d | 21720 | 9 | 48.66 | 6 | alias (secondary eclipse at phase 0.250, 92% of the transit's depth (SNR 36.7): a companion that bright is a star (eclipsing binary)) |
| 56.38669 d | 20060 | 9 | 44.8 | 5 | alias (one transit deviates (epoch 20, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (17872 and 21700 ppm): an eclipsing binary at 112.7734 d?; secondary eclipse at phase 0.334, 107% of the transit's depth (SNR 38.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-38 b subtracted; 444,251 points over 1459.46 d, white noise 178.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 35.9. Listed: 18.79276 d (10640 ppm, SNR 1186, 67 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.79276 d | 10640 | 8.63 | 1186 | 67 | threshold (inconsistent depths: χ²/dof 33662.5; odd/even depths differ by 6.4σ; odd/even depths differ by 5.9σ (10576 and 10682 ppm): an eclipsing binary at 37.5855 d?; secondary eclipse at phase 0.494, 651 ppm (SNR 79.7): the planet's dayside, or an eclipsing binary) |
| 9.397985 d | 5020 | 9.14 | 868.4 | 128 | alias (inconsistent depths: χ²/dof 24172.5; odd/even depths differ by 792.6σ; odd/even depths differ by 792.3σ (698 and 9874 ppm): an eclipsing binary at 18.7960 d?) |
| 37.59675 d | 10780 | 8.55 | 855.2 | 34 | alias (inconsistent depths: χ²/dof 33606.3; odd/even depths differ by 85.8σ; odd/even depths differ by 86.3σ (9588 and 11776 ppm): an eclipsing binary at 75.1935 d?; secondary eclipse at phase 0.501, 93% of the transit's depth (SNR 801.2): a companion that bright is a star (eclipsing binary)) |
| 56.39348 d | 11740 | 9.01 | 803.1 | 23 | alias (inconsistent depths: χ²/dof 37180.3; odd/even depths differ by 24.4σ; odd/even depths differ by 24.3σ (11365 and 12075 ppm): an eclipsing binary at 112.7870 d?; secondary eclipse at phase 0.667, 82% of the transit's depth (SNR 621.2): a companion that bright is a star (eclipsing binary)) |
| 75.17147 d | 12020 | 8.44 | 699.7 | 18 | alias (inconsistent depths: χ²/dof 37963.2; odd/even depths differ by 44.4σ; odd/even depths differ by 42.5σ (11194 and 12670 ppm): an eclipsing binary at 150.3429 d?; secondary eclipse at phase 0.750, 91% of the transit's depth (SNR 589.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-38 b subtracted; 602,175 points over 5568.63 d, white noise 192.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 90.6. Listed: 18.79453 d (9902 ppm, SNR 1179, 79 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.79453 d | 9902 | 9.39 | 1179 | 79 | threshold (inconsistent depths: χ²/dof 30817.1; odd/even depths differ by 15.0σ; odd/even depths differ by 14.7σ (9783 and 10030 ppm): an eclipsing binary at 37.5891 d?; secondary eclipse at phase 0.496, 671 ppm (SNR 85.5): the planet's dayside, or an eclipsing binary) |
| 9.398096 d | 5029 | 9.14 | 868.5 | 151 | alias (inconsistent depths: χ²/dof 20374.8; odd/even depths differ by 794.9σ; odd/even depths differ by 794.9σ (692 and 9912 ppm): an eclipsing binary at 18.7962 d?) |
| 37.59601 d | 10770 | 8.55 | 855.8 | 41 | alias (inconsistent depths: χ²/dof 28014.6; odd/even depths differ by 85.6σ; odd/even depths differ by 86.0σ (9576 and 11749 ppm): an eclipsing binary at 75.1920 d?; secondary eclipse at phase 0.501, 93% of the transit's depth (SNR 803.3): a companion that bright is a star (eclipsing binary)) |
| 56.3877 d | 11200 | 9.79 | 799.1 | 26 | alias (inconsistent depths: χ²/dof 34099.0; odd/even depths differ by 40.6σ; odd/even depths differ by 40.3σ (10651 and 11783 ppm): an eclipsing binary at 112.7754 d?; secondary eclipse at phase 0.667, 83% of the transit's depth (SNR 623.6): a companion that bright is a star (eclipsing binary)) |
| 93.98683 d | 13020 | 8.71 | 689.3 | 16 | unstable (inconsistent depths: χ²/dof 33103.6; odd/even depths differ by 43.3σ; odd/even depths differ by 43.8σ (13840 and 12186 ppm): an eclipsing binary at 187.9737 d?; secondary eclipse at phase 0.200, 78% of the transit's depth (SNR 504.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

