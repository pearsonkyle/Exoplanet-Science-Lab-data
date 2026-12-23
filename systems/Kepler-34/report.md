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

**Kepler:** Kepler-34 b subtracted; 575,702 points over 1459.46 d, white noise 315.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 341. Listed: 27.79542 d (267800 ppm, SNR 19960, 44 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.79542 d | 267800 | 6.85 | 19960 | 44 | threshold (inconsistent depths: χ²/dof 77335.0; odd/even depths differ by 256.0σ; odd/even depths differ by 253.8σ (264451 and 271264 ppm): an eclipsing binary at 55.5908 d?; secondary eclipse at phase 0.378, 48% of the transit's depth (SNR 7068.3): a companion that bright is a star (eclipsing binary)) |
| 13.89793 d | 140300 | 6.65 | 14330 | 85 | alias (inconsistent depths: χ²/dof 2307354.0; odd/even depths differ by 13807.2σ; odd/even depths differ by 13851.4σ (2 and 271564 ppm): an eclipsing binary at 27.7959 d?; secondary eclipse at phase 0.761, 31% of the transit's depth (SNR 4144.5): a companion that bright is a star (eclipsing binary)) |
| 55.59115 d | 259500 | 7.41 | 14220 | 22 | alias (inconsistent depths: χ²/dof 135371.7; odd/even depths differ by 326.1σ; odd/even depths differ by 299.4σ (254860 and 265840 ppm): an eclipsing binary at 111.1823 d?; secondary eclipse at phase 0.501, 96% of the transit's depth (SNR 13643.2): a companion that bright is a star (eclipsing binary)) |
| 83.38593 d | 256900 | 7.14 | 11620 | 16 | alias (inconsistent depths: χ²/dof 6935.5; odd/even depths differ by 18.8σ; odd/even depths differ by 5.3σ (257274 and 257040 ppm): an eclipsing binary at 166.7719 d?; secondary eclipse at phase 0.333, 99% of the transit's depth (SNR 11433.3): a companion that bright is a star (eclipsing binary)) |
| 9.265189 d | 84360 | 6.86 | 11210 | 138 | alias (inconsistent depths: χ²/dof 2000489.2; odd/even depths differ by 186.5σ; odd/even depths differ by 174.4σ (83064 and 85689 ppm): an eclipsing binary at 18.5304 d?; secondary eclipse at phase 0.139, 35% of the transit's depth (SNR 3458.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

