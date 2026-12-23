# TOI-4562

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349576261 | 44 | 30 min, 2 min | 539,795 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 3.868 d in 43 of 44 sectors; 5-95 % range 13.13 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **3.868 d** (TESS).

## TOI-4562 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4562 b subtracted; 537,315 points over 2720.47 d, white noise 2276 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.01. Listed: 45.02013 d (2656 ppm, SNR 20.05, 20 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.03332 d | 3823 | 3.76 | 22.93 | 13 | residue (inconsistent depths: χ²/dof 78.4; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (2909 and 4941 ppm): an eclipsing binary at 150.0666 d?) |
| 45.02013 d | 2656 | 3.74 | 20.05 | 20 | threshold (inconsistent depths: χ²/dof 56.7) |
| 56.27573 d | 2508 | 4.03 | 18.81 | 20 | residue (inconsistent depths: χ²/dof 56.2; odd/even depths differ by 18.3σ; odd/even depths differ by 17.3σ (-46 and 4720 ppm): an eclipsing binary at 112.5515 d?) |
| 90.04163 d | 2547 | 4 | 15.08 | 12 | alias (inconsistent depths: χ²/dof 61.6; odd/even depths differ by 12.6σ; odd/even depths differ by 12.0σ (15 and 4228 ppm): an eclipsing binary at 180.0833 d?; secondary eclipse at phase 0.500, 96% of the transit's depth (SNR 11.8): a companion that bright is a star (eclipsing binary)) |
| 37.51789 d | 1607 | 4.18 | 14.02 | 26 | alias (inconsistent depths: χ²/dof 43.4; odd/even depths differ by 15.4σ; odd/even depths differ by 15.0σ (3439 and 53 ppm): an eclipsing binary at 75.0358 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

