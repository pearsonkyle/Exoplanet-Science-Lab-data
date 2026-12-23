# Kepler-1876

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171883078 | 9 | 30 min, 2 min, 10 min | 101,670 | 2458683 to 2460559 |
| Kepler | kplr005905822 | 23 | 29 min, 59 s | 495,410 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.295 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1876 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 173 | folded (SNR 19.6) | — | 0.00495 +0.00019 −0.00021 | 89.19 +0.58 −0.81 | 0.153 +0.154 −0.110 | 10.85 +0.34 −0.35 | 4.855 +0.165 −0.175 | 24 +2 −2 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455691.23191 ± 0.0045, P 6.9920399 ± 0.0000742 d, 25.7 ppm in the fold.

Kepler fit: 88 of 176 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (70 velocities: HARPN HARPN · DRS 3.3.12, 70; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 1.675 m/s, mass < 0.01613 M Jup (95%), e 0.408 +0.336 −0.278 (consistent with zero: under 0.84 at 95%). The catalogue: K 0.71 m/s, 0.00755124 M Jup, e 0.098.

![Kepler-1876 b folded, Kepler](figures/Kepler-1876_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1876 b subtracted; 101,257 points over 1875.82 d, white noise 648.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.04741 d | 536.9 | 9.39 | 7.73 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 69.70196 d | 486 | 11.1 | 7.287 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 70.88137 d | 441.5 | 11.2 | 7.029 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 89.36362 d | 587.4 | 6.71 | 6.856 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 26.95982 d | 348.1 | 4.67 | 6.805 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1876 b subtracted; 493,270 points over 1470.43 d, white noise 50.72 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Listed: 74.33828 d (176.7 ppm, SNR 16.25, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.33828 d | 176.7 | 0.913 | 16.25 | 4 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 46.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.6σ; odd/even depths differ by 11.2σ (290 and 48 ppm): an eclipsing binary at 148.6766 d?) |
| 65.37793 d | 137.6 | 0.875 | 13.64 | 5 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 22, 51.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.7σ; odd/even depths differ by 11.3σ (41 and 271 ppm): an eclipsing binary at 130.7559 d?) |
| 23.7028 d | 70.72 | 0.897 | 11.86 | 15 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 62, 53.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.1σ; odd/even depths differ by 6.1σ (36 and 106 ppm): an eclipsing binary at 47.4056 d?) |
| 49.56312 d | 94.83 | 0.893 | 11.38 | 7 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 29, 52.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ; odd/even depths differ by 7.3σ (155 and 33 ppm): an eclipsing binary at 99.1262 d?) |
| 11.85142 d | 41.19 | 0.962 | 10.26 | 27 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 124, 53.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 6.3σ (16 and 66 ppm): an eclipsing binary at 23.7028 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1876 b subtracted; 594,758 points over 5605.67 d, white noise 52.06 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.3411 d | 53.8 | 3.02 | 8.924 | 19 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 19, 21.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (77 and 29 ppm): an eclipsing binary at 148.6822 d?) |
| 83.07312 d | 43.22 | 4 | 8.701 | 18 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 17, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (62 and 29 ppm): an eclipsing binary at 166.1462 d?) |
| 86.6418 d | 36.71 | 5.62 | 7.728 | 15 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, 29.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (25 and 59 ppm): an eclipsing binary at 173.2836 d?) |
| 23.29701 d | 43.86 | 0.817 | 7.618 | 22 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 63, 52.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 4.3σ (72 and 22 ppm): an eclipsing binary at 46.5940 d?) |
| 62.43897 d | 25.75 | 5.6 | 7.501 | 27 | alias (inconsistent depths: χ²/dof 5.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

