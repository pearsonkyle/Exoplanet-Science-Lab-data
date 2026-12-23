# TOI-4504

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349972412 | 41 | 30 min, 2 min | 500,309 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 29 sectors; 5-95 % range 3.929 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4504 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 408 | folded (SNR 20.3) | — | 0.02580 +0.00106 −0.00116 | 86.00 +0.80 −0.71 | 0.539 +0.073 −0.101 | 7.71 +0.28 −0.32 | 2.105 +0.106 −0.076 | 666 +56 −59 | ok, 202 windows |

TESS: too shallow to time transit by transit; all 477 transits folded at one period: T0 2459686.24481 ± 0.00181, P 2.4261476 ± 0.00000558 d, 653 ppm in the fold.

TESS fit: 202 of 404 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (48 velocities: Gaia RVS, 48): the sets are too coarse for this planet: K < 8769 m/s, mass < 28.95 M Jup (95%), e held.

![TOI-4504 b folded, TESS](figures/TOI-4504_b_tess_fold.svg)

## TOI-4504 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## TOI-4504 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4504 b, TOI-4504 c, TOI-4504 d subtracted; 498,094 points over 2720.51 d, white noise 4218 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.81529 d | 2547 | 5.6 | 23.25 | 13 | residue (inconsistent depths: χ²/dof 104.6; odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (1900 and 3144 ppm): an eclipsing binary at 167.6306 d?) |
| 62.00498 d | 2021 | 6.52 | 20.7 | 13 | unstable (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 123.7; odd/even depths differ by 19.9σ; odd/even depths differ by 19.7σ (4097 and 236 ppm): an eclipsing binary at 124.0100 d?) |
| 49.60113 d | 1535 | 6.49 | 17.29 | 17 | unstable (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 98.0; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (1893 and 1281 ppm): an eclipsing binary at 99.2023 d?) |
| 55.88567 d | 1523 | 5.81 | 16.82 | 18 | unstable (inconsistent depths: χ²/dof 87.5) |
| 20.95149 d | 905.9 | 5.29 | 15.29 | 47 | threshold (inconsistent depths: χ²/dof 43.7; odd/even depths differ by 6.8σ; odd/even depths differ by 7.0σ (485 and 1310 ppm): an eclipsing binary at 41.9030 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

