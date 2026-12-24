# Kepler-828

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158386765 | 2 | 2 min | 30,048 | 2460480 to 2460533 |
| Kepler | kplr006934291 | 22 | 29 min, 59 s | 456,844 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 24.73 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-828 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| Kepler | 2222 | folded (SNR 49.2) | — | 0.01655 +0.00048 −0.00053 | 84.03 +2.39 −1.62 | 0.403 +0.092 −0.153 | 3.85 +0.16 −0.14 | 1.060 +0.041 −0.019 | 274 +16 −17 | ok, 729 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2390 transits folded at one period: T0 2455694.48748 ± 0.000919, P 0.5678564 ± 0.00000124 d, 280 ppm in the fold.

Kepler fit: 729 of 2187 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-828 b folded, Kepler](figures/Kepler-828_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-828 b subtracted; 29,857 points over 53.2488 d, white noise 20850 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.035255 d | 11820 | 0.172 | 6.918 | 40 | alias |
| 0.5176201 d | 6029 | 0.26 | 6.139 | 80 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (2783 and 9627 ppm): an eclipsing binary at 1.0352 d?) |
| 0.8363337 d | 6011 | 0.354 | 5.543 | 48 | candidate |
| 8.316636 d | 11390 | 0.76 | 5.543 | 6 | candidate |
| 1.672721 d | 6352 | 0.527 | 5.147 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-828 b subtracted; 455,852 points over 1459.45 d, white noise 328 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.48604 d | 220.2 | 4.34 | 6.937 | 16 | candidate (one transit deviates (epoch 6, 3.3σ; another planet's transit or a gap's edge?)) |
| 19.84346 d | 215.9 | 1.1 | 6.727 | 24 | candidate |
| 12.17486 d | 97.07 | 2.7 | 5.975 | 103 | alias (one transit deviates (epoch 9, 4.3σ; another planet's transit or a gap's edge?)) |
| 2.723737 d | 55.58 | 1.52 | 5.453 | 461 | alias |
| 0.775631 d | 40.38 | 0.754 | 5.258 | 361 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-828 b subtracted; 485,886 points over 5568.63 d, white noise 334.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.8431 d | 226.9 | 1.02 | 7.003 | 20 | candidate |
| 81.48447 d | 238.7 | 3.68 | 6.979 | 17 | candidate (one transit deviates (epoch 6, 3.1σ; another planet's transit or a gap's edge?)) |
| 7.09415 d | 134.8 | 0.85 | 6.475 | 44 | alias |
| 9.921504 d | 135.3 | 1.16 | 6.247 | 68 | alias (one transit deviates (epoch 76, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (66 and 203 ppm): an eclipsing binary at 19.8430 d?) |
| 12.1747 d | 98.24 | 2.7 | 6.125 | 107 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

