# TOI-2525

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 149601126 | 38 | 30 min, 2 min, 3 min | 444,689 | 2458325 to 2460988 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 27 sectors; 5-95 % range 6.603 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2525 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 4.45) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.45; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## TOI-2525 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 12 | 3.99 | 0.11599 +0.00122 −0.00136 | 89.91 +0.06 −0.08 | 0.087 +0.077 −0.061 | 60.94 +0.70 −0.71 | 6.402 +0.059 −0.060 | 13455 +284 −314 | ok, 12 windows |

**All missions on one line:** 12 times over 7.1 yr; T0 2459911.162827 ± 0.011300, P 49.24276373 ± 7.2e-4 d; χ²ᵣ 182.6, scatter 47.78 min (median error 3.99 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 428.43 d, half-amplitude 70.08 ± 1.7 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000515.

![O − C of TOI-2525 c](figures/TOI-2525_c_oc.svg)

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 2846 m/s, mass < 44.44 M Jup (95%), e held. The catalogue: K 41.2 m/s, 0.657 M Jup, e 0.157.

![TOI-2525 c folded, TESS](figures/TOI-2525_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2525 b, TOI-2525 c subtracted; 442,617 points over 2662.86 d, white noise 6846 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.35458 d | 1887 | 2.87 | 12.02 | 39 | residue (inconsistent depths: χ²/dof 11.9; odd/even depths differ by 4.2σ; odd/even depths differ by 4.0σ (1275 and 2532 ppm): an eclipsing binary at 46.7092 d?; secondary eclipse at phase 0.803, 63% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 92.91276 d | 2871 | 4.02 | 10.6 | 10 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 25.0; odd/even depths differ by 5.8σ; odd/even depths differ by 5.6σ (635 and 3896 ppm): an eclipsing binary at 185.8255 d?; secondary eclipse at phase 0.474, 75% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 70.10847 d | 3217 | 2.86 | 10.22 | 11 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 13.6) |
| 11.67797 d | 949.2 | 3.72 | 9.735 | 75 | residue (inconsistent depths: χ²/dof 8.6; odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (389 and 1544 ppm): an eclipsing binary at 23.3559 d?) |
| 61.97389 d | 2297 | 3.28 | 9.659 | 15 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 16.5) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

