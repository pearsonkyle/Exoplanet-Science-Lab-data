# Kepler-433

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169556484 | 5 | 2 min | 91,929 | 2459770 to 2460559 |
| Kepler | kplr005728139 | 22 | 29 min, 59 s | 480,735 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 16.92 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-433 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | folded (SNR 9.3) | — | 0.06846 +0.00385 −0.00365 | 87.11 +2.04 −1.84 | 0.319 +0.185 −0.225 | 6.28 +0.36 −0.38 | 6.575 +0.384 −0.375 | 4686 +541 −486 | ok, 26 windows |
| Kepler | 227 | 227 | 1.71 | — | — | — | — | — | — | no posterior, 227 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2460165.73703 ± 0.00513, P 5.3338388 ± 0.00012 d, 4470 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 57 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 2.7 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 227 times over 4.0 yr; T0 2455658.412403 ± 0.000079, P 5.33408245 ± 1.0e-6 d; χ²ᵣ 1.068, scatter 1.853 min (median error 1.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): -136.5 ± 177 ms/yr (ΔBIC 4.792).

![O − C of Kepler-433 b](figures/Kepler-433_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 228 times over 15.17 yr (Kepler 227, TESS 1): dP/dt 68.16 ± 139 ms/yr (ΔBIC 5.188). No flag.

![All published times of Kepler-433 b](figures/Kepler-433_b_baseline.svg)

![Kepler-433 b folded, TESS](figures/Kepler-433_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-433 b subtracted; 91,589 points over 789.307 d, white noise 19580 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.15911 d | 10880 | 3.81 | 6.653 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 13.94149 d | 6863 | 1.52 | 5.987 | 10 | candidate |
| 11.57499 d | 3636 | 4.1 | 5.057 | 11 | candidate |
| 1.694519 d | 3714 | 0.422 | 4.767 | 74 | candidate |
| 2.513106 d | 1528 | 3.59 | 4.57 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-433 b subtracted; 479,761 points over 1459.45 d, white noise 268.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.334092 d | 82.74 | 9.17 | 11.08 | 238 | residue (inconsistent depths: χ²/dof 2.9) |
| 2.666973 d | 55.14 | 8.62 | 10.12 | 476 | residue (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 5.2σ; odd/even depths differ by 4.8σ (33 and 85 ppm): an eclipsing binary at 5.3339 d?) |
| 0.8888753 d | 35.73 | 6.21 | 9.939 | 1419 | alias (inconsistent depths: χ²/dof 1.2) |
| 1.777858 d | 41.89 | 7.59 | 8.892 | 715 | residue (inconsistent depths: χ²/dof 1.7) |
| 0.7226652 d | 30.45 | 5.26 | 8.834 | 1744 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-433 b subtracted; 571,364 points over 5594.7 d, white noise 270.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.334059 d | 86.81 | 9.17 | 11.7 | 264 | residue (inconsistent depths: χ²/dof 2.8) |
| 2.667029 d | 57.85 | 8.62 | 10.69 | 528 | residue (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 5.8σ; odd/even depths differ by 5.2σ (33 and 89 ppm): an eclipsing binary at 5.3341 d?) |
| 21.3317 d | 113.2 | 12.9 | 9.099 | 66 | residue (inconsistent depths: χ²/dof 2.4) |
| 16.00105 d | 109 | 9.23 | 8.771 | 91 | residue (inconsistent depths: χ²/dof 2.1) |
| 10.66802 d | 93.1 | 8.66 | 8.624 | 134 | residue (inconsistent depths: χ²/dof 3.2; secondary eclipse at phase 0.502, 92% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

