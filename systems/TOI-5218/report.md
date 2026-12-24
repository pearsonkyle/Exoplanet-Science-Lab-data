# TOI-5218

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 259172249 | 26 | 10 min, 2 min | 288,680 | 2459391 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 16 sectors; 5-95 % range 19.57 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 5.755 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 1.683 mmag (an upper bound).

## TOI-5218 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 142 | folded (SNR 53.6) | — | 0.12937 +0.00196 −0.00223 | 88.20 +0.29 −0.27 | 0.457 +0.055 −0.064 | 14.58 +0.43 −0.45 | 2.325 +0.033 −0.030 | 16738 +511 −572 | ok, 142 windows |

TESS: too shallow to time transit by transit; all 170 transits folded at one period: T0 2460027.09282 ± 0.00177, P 4.2914468 ± 0.0000207 d, 16200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![TOI-5218 b folded, TESS](figures/TOI-5218_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-5218 b subtracted; 287,206 points over 1272.14 d, white noise 18970 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.81383 d | 13330 | 2.29 | 9.381 | 7 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 11, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.3σ (37786 and 6242 ppm): an eclipsing binary at 193.6277 d?) |
| 98.53164 d | 15320 | 2.71 | 9.23 | 4 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.1σ (35627 and 4222 ppm): an eclipsing binary at 197.0633 d?) |
| 71.90367 d | 13140 | 2.14 | 8.807 | 7 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 23.3; odd/even depths differ by 7.5σ; odd/even depths differ by 7.6σ (23082 and 1072 ppm): an eclipsing binary at 143.8073 d?) |
| 59.11809 d | 10060 | 2.58 | 7.621 | 9 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 18, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.5σ (3702 and 18327 ppm): an eclipsing binary at 118.2362 d?) |
| 69.34652 d | 7546 | 2.5 | 7.203 | 10 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 15, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (13031 and 3173 ppm): an eclipsing binary at 138.6930 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

