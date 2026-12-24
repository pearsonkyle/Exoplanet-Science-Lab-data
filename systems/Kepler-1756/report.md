# Kepler-1756

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005542466 | 16 | 29 min, 59 s | 313,649 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: 6.508 d in 1 of 9 seasons (not reliable), rms beyond its errors 7.799 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.913 mmag (an upper bound).

## Kepler-1756 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 410 | folded (SNR 14.5) | — | 0.01552 +0.00078 −0.00079 | 85.78 +0.90 −0.72 | 0.627 +0.074 −0.111 | 8.48 +0.54 −0.45 | 1.692 +0.112 −0.083 | 241 +25 −24 | ok, 410 windows |

Kepler: too shallow to time transit by transit; all 447 transits folded at one period: T0 2455712.90125 ± 0.00145, P 2.3557483 ± 0.00000833 d, 218 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1756 b folded, Kepler](figures/Kepler-1756_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1756 b subtracted; 312,942 points over 1421.19 d, white noise 501.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Listed: 12.89015 d (427.9 ppm, SNR 17.3, 77 transits); 4.746635 d (211.6 ppm, SNR 11.2, 203 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.89015 d | 427.9 | 3.23 | 17.3 | 77 | threshold |
| 25.77982 d | 488.9 | 2.79 | 13.02 | 39 | alias (secondary eclipse at phase 0.500, 83% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 6.445103 d | 220.3 | 2.98 | 12.02 | 151 | alias (inconsistent depths: χ²/dof 2.2; odd/even depths differ by 12.2σ; odd/even depths differ by 11.8σ (12 and 445 ppm): an eclipsing binary at 12.8902 d?) |
| 38.66996 d | 447.4 | 3.92 | 11.82 | 27 | alias (secondary eclipse at phase 0.667, 79% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 4.746635 d | 211.6 | 2.12 | 11.2 | 203 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

