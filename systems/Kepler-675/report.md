# Kepler-675

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27006665 | 4 | 2 min | 65,377 | 2460368 to 2460584 |
| Kepler | kplr011918099 | 15 | 29 min, 59 s | 187,756 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 27.95 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-675 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 481 | folded (SNR 71.9) | — | 0.02733 +0.00070 −0.00057 | 88.45 +1.07 −0.90 | 0.240 +0.130 −0.164 | 8.89 +0.24 −0.33 | 2.007 +0.042 −0.045 | 747 +39 −31 | ok, 536 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 575 transits folded at one period: T0 2455694.30549 ± 0.0017, P 2.3374313 ± 0.00000944 d, 810 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-675 b folded, Kepler](figures/Kepler-675_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-675 b subtracted; 65,025 points over 216.64 d, white noise 36020 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.35766 d | 18040 | 1.91 | 5.554 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 3.710793 d | 8395 | 0.674 | 5.451 | 27 | candidate |
| 1.732716 d | 6626 | 0.442 | 4.967 | 53 | candidate |
| 3.187638 d | 7708 | 0.615 | 4.962 | 29 | candidate |
| 1.014319 d | 3270 | 0.875 | 4.501 | 90 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-675 b subtracted; 187,276 points over 1459.45 d, white noise 457.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.240675 d | 350.3 | 0.775 | 11.25 | 13 | threshold (one transit deviates (epoch 183, -4.6σ; another planet's transit or a gap's edge?)) |
| 14.48136 d | 444.6 | 0.598 | 8.733 | 7 | alias |
| 21.7221 d | 450.1 | 0.719 | 7.834 | 4 | alias |
| 1.448128 d | 95.15 | 0.906 | 7.322 | 62 | alias |
| 3.62035 d | 144.1 | 0.82 | 6.733 | 25 | alias (odd/even depths differ by 7.8σ (341 and 6 ppm): an eclipsing binary at 7.2407 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-675 b subtracted; 252,343 points over 5619.82 d, white noise 468.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.240683 d | 351.7 | 0.774 | 11.32 | 26 | threshold |
| 14.48156 d | 314 | 0.976 | 7.904 | 12 | alias |
| 21.72207 d | 445.4 | 0.719 | 7.845 | 8 | alias |
| 1.448124 d | 95.97 | 0.906 | 7.396 | 126 | alias |
| 3.620352 d | 136.7 | 0.89 | 6.648 | 51 | alias (odd/even depths differ by 7.9σ (323 and -2 ppm): an eclipsing binary at 7.2407 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

