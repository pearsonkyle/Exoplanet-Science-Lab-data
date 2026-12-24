# HD 39091

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 261136679 | 24 | 2 min | 393,701 | 2458325 to 2460907 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 5.653 d in 1 of 24 sectors (not reliable); 5-95 % range 0.2224 ppt. ZTF: none (south of its sky, or too bright).

## pi Men c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 93 | 91 | 1.69 | 0.01718 +0.00009 −0.00008 | 87.07 +0.13 −0.14 | 0.643 +0.018 −0.018 | 12.57 +0.23 −0.24 | 3.010 +0.007 −0.007 | 295 +3 −3 | ok, 91 windows |

**All missions on one line:** 91 times over 7.1 yr; T0 2459754.567900 ± 0.000128, P 6.26782218 ± 9.7e-7 d; χ²ᵣ 1.123, scatter 3.261 min (median error 1.69 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8.966 ± 85.4 ms/yr (ΔBIC 4.498).

![O − C of pi Men c](figures/pi_Men_c_oc.svg)

**Velocities:** no posterior.

![pi Men c folded, TESS](figures/pi_Men_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** pi Men c subtracted; 391,758 points over 2581.72 d, white noise 136.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.86126 d | 772.5 | 1.74 | 40.26 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 84.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 38.0σ; odd/even depths differ by 37.8σ (84 and 1538 ppm): an eclipsing binary at 199.7225 d?) |
| 96.01835 d | 622.1 | 2.2 | 40.21 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 92.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.7σ; odd/even depths differ by 26.0σ (46 and 906 ppm): an eclipsing binary at 192.0367 d?) |
| 73.18782 d | 348.4 | 2.18 | 29.2 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 98.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.6σ; odd/even depths differ by 32.5σ (778 and 8 ppm): an eclipsing binary at 146.3756 d?) |
| 67.79235 d | 276.2 | 2.12 | 27.23 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 101.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.6σ; odd/even depths differ by 16.3σ (393 and 39 ppm): an eclipsing binary at 135.5847 d?) |
| 41.21385 d | 222.3 | 2.3 | 26.04 | 11 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 1035.7; odd/even depths differ by 14.1σ; odd/even depths differ by 13.4σ (12 and 287 ppm): an eclipsing binary at 82.4277 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

