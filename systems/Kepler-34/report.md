# Kepler-34

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008572936 | 25 | 29 min, 59 s | 577,865 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: 10.97 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-34 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-34 b subtracted; 576,055 points over 1459.46 d, white noise 315.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 337. Listed: 27.79542 d (268000 ppm, SNR 19830, 44 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.79542 d | 268000 | 6.85 | 19830 | 44 | threshold (inconsistent depths: χ²/dof 76780.6; odd/even depths differ by 269.5σ; odd/even depths differ by 267.3σ (264421 and 271645 ppm): an eclipsing binary at 55.5908 d?; secondary eclipse at phase 0.378, 48% of the transit's depth (SNR 7065.3): a companion that bright is a star (eclipsing binary)) |
| 13.89793 d | 140200 | 6.65 | 14210 | 85 | alias (inconsistent depths: χ²/dof 2276396.9; odd/even depths differ by 13713.2σ; odd/even depths differ by 13757.6σ (1 and 271732 ppm): an eclipsing binary at 27.7959 d?; secondary eclipse at phase 0.761, 31% of the transit's depth (SNR 4142.6): a companion that bright is a star (eclipsing binary)) |
| 55.59131 d | 273600 | 6.74 | 14150 | 22 | alias (inconsistent depths: χ²/dof 113567.9; odd/even depths differ by 333.2σ; odd/even depths differ by 278.4σ (268230 and 279039 ppm): an eclipsing binary at 111.1826 d?; secondary eclipse at phase 0.501, 93% of the transit's depth (SNR 13215.6): a companion that bright is a star (eclipsing binary)) |
| 83.3867 d | 257200 | 7.14 | 11550 | 16 | alias (inconsistent depths: χ²/dof 11175.6; odd/even depths differ by 44.2σ; odd/even depths differ by 57.9σ (258770 and 256189 ppm): an eclipsing binary at 166.7734 d?; secondary eclipse at phase 0.333, 100% of the transit's depth (SNR 11460.1): a companion that bright is a star (eclipsing binary)) |
| 9.265117 d | 81760 | 7.27 | 11150 | 139 | alias (inconsistent depths: χ²/dof 1984726.3; odd/even depths differ by 129.5σ; odd/even depths differ by 161.0σ (80608 and 82971 ppm): an eclipsing binary at 18.5302 d?; secondary eclipse at phase 0.136, 33% of the transit's depth (SNR 3320.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

