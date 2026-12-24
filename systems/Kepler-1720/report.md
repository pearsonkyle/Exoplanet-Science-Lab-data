# Kepler-1720

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272839596 | 4 | 2 min | 68,325 | 2460313 to 2460559 |
| Kepler | kplr010155434 | 16 | 29 min, 59 s | 338,963 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 18.14 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 9.975 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 1.605 mmag (an upper bound).

## Kepler-1720 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.88) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 39.7) | — | 0.02618 +0.00066 −0.00061 | 88.74 +0.16 −0.16 | 0.635 +0.046 −0.055 | 28.81 +1.39 −1.36 | 2.720 +0.064 −0.068 | 685 +35 −32 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455699.77392 ± 0.00203, P 12.7063061 ± 0.0000611 d, 682 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1720 b folded, Kepler](figures/Kepler-1720_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1720 b subtracted; 67,957 points over 246.344 d, white noise 19880 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.61176 d | 13350 | 0.891 | 5.822 | 3 | candidate |
| 6.006454 d | 6794 | 0.601 | 5.672 | 17 | candidate |
| 5.461163 d | 5497 | 0.992 | 5.611 | 16 | candidate |
| 3.997193 d | 4408 | 0.972 | 5.525 | 24 | candidate |
| 21.23933 d | 8980 | 1.06 | 5.328 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1720 b subtracted; 338,034 points over 1459.46 d, white noise 280.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.64405 d | 1423 | 0.433 | 10.84 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.9σ; odd/even depths differ by 14.9σ (340 and 5251 ppm): an eclipsing binary at 199.2881 d?) |
| 98.4384 d | 1241 | 0.515 | 10.84 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.8σ; odd/even depths differ by 8.5σ (324 and 2328 ppm): an eclipsing binary at 196.8768 d?) |
| 84.72797 d | 1127 | 0.343 | 10.3 | 2 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 17, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.0σ; odd/even depths differ by 19.8σ (7663 and 437 ppm): an eclipsing binary at 169.4559 d?) |
| 46.42965 d | 1146 | 0.281 | 10.06 | 5 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 31, 17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.8σ (2242 and 295 ppm): an eclipsing binary at 92.8593 d?) |
| 67.79527 d | 1048 | 0.426 | 9.727 | 2 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 21, 11.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1720 b subtracted; 406,083 points over 5594.7 d, white noise 285.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.53304 d | 913.7 | 0.312 | 8.136 | 6 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 30, 17.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.2σ; odd/even depths differ by 10.0σ (198 and 2504 ppm): an eclipsing binary at 95.0661 d?) |
| 43.11537 d | 450 | 0.883 | 8.016 | 8 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 33, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.5σ (642 and 167 ppm): an eclipsing binary at 86.2307 d?) |
| 66.16231 d | 607.9 | 0.645 | 7.905 | 5 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 22, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 6.7σ (128 and 1160 ppm): an eclipsing binary at 132.3246 d?) |
| 59.94892 d | 545.6 | 0.539 | 7.739 | 5 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 24, 16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 3.7σ (254 and 800 ppm): an eclipsing binary at 119.8978 d?) |
| 43.71907 d | 384 | 0.815 | 7.438 | 8 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 33, 16.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 4.2σ (605 and 169 ppm): an eclipsing binary at 87.4381 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

