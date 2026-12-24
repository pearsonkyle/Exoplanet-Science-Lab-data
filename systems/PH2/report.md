# PH2

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416279912 | 16 | 30 min, 2 min, 3 min | 197,330 | 2458683 to 2460584 |
| Kepler | kplr012735740 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 14 sectors; 5-95 % range 3.259 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 14.5 mmag (an upper bound).

## PH2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 3.31 | 0.08748 +0.00135 −0.00169 | 89.94 +0.04 −0.05 | 0.185 +0.125 −0.127 | 191.41 +3.99 −5.24 | 10.812 +0.149 −0.131 | 7652 +238 −293 | ok, 1 window |
| Kepler | 5 | 5 | 0.475 | 0.09050 +0.00054 −0.00048 | 89.89 +0.02 −0.02 | 0.316 +0.042 −0.052 | 186.74 +2.73 −2.52 | 10.829 +0.029 −0.026 | 8191 +98 −86 | ok, 5 windows |

**All missions on one line:** 6 times over 14.7 yr; T0 2455761.123028 ± 0.000289, P 282.52562780 ± 1.6e-4 d; χ²ᵣ 3.655, scatter 2.799 min (median error 0.515 min). No flag.

![O − C of PH2 b](figures/PH2_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 5 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.09044 +0.00044 −0.00047, i 89.89 +0.02 −0.02°, P 282.52563543 d (+7.9e-5 −8.3e-5), converged. Each mission alone: Kepler 0.0905042 ± 0.000509, TESS 0.087477 ± 0.00152 (1.89σ apart).

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1934 m/s, mass < 59.77 M Jup (95%), e held. The catalogue: K 9 m/s, 0.274 M Jup, e 0.215.

![PH2 b folded, TESS](figures/PH2_b_tess_fold.svg)

![PH2 b folded, Kepler](figures/PH2_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** PH2 b subtracted; 196,195 points over 1900.97 d, white noise 3470 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.35535 d | 4400 | 5.99 | 8.227 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 3.3σ (1163 and 4438 ppm): an eclipsing binary at 176.7107 d?) |
| 86.87774 d | 2350 | 1.93 | 7.859 | 4 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 18, 3.2σ; another planet's transit or a gap's edge?)) |
| 91.51585 d | 6202 | 3.34 | 7.817 | 1 |  (1 transit with data) |
| 79.66883 d | 2071 | 1.43 | 7.416 | 6 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 20, 4.2σ; another planet's transit or a gap's edge?)) |
| 97.59471 d | 2555 | 2.19 | 7.035 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 16, 2.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** PH2 b subtracted; 65,027 points over 1470.42 d, white noise 104.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.63103 d | 136.7 | 1.26 | 7.634 | 11 | residue (one transit deviates (epoch 19, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 5.7σ (252 and 46 ppm): an eclipsing binary at 141.2621 d?) |
| 58.98429 d | 116.1 | 1.37 | 7.426 | 19 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 16, 8.1σ; another planet's transit or a gap's edge?)) |
| 77.93724 d | 82.5 | 3.48 | 7.071 | 17 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (43 and 117 ppm): an eclipsing binary at 155.8745 d?) |
| 47.77648 d | 77.25 | 2.29 | 6.954 | 28 | alias |
| 66.90072 d | 67.28 | 4.35 | 6.942 | 19 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 19, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** PH2 b subtracted; 261,255 points over 5630.8 d, white noise 109.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.36. Listed: 56.50494 d (378.9 ppm, SNR 22.61, 16 transits); 40.36047 d (270.4 ppm, SNR 20.17, 32 transits); 80.72102 d (519.5 ppm, SNR 19.35, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.17594 d | 384.5 | 2.56 | 27.6 | 18 | residue (inconsistent depths: χ²/dof 106.0; odd/even transits offset by 51.4 min (16.7σ): an eccentric eclipsing binary at 188.3519 d?) |
| 56.50494 d | 378.9 | 1.17 | 22.61 | 16 | threshold (inconsistent depths: χ²/dof 57.4; odd/even depths differ by 11.2σ; odd/even depths differ by 3.5σ (361 and 480 ppm): an eclipsing binary at 113.0099 d?; odd/even transits offset by 43.4 min (40.6σ): an eccentric eclipsing binary at 113.0099 d?) |
| 70.63088 d | 366.1 | 1.54 | 22.58 | 24 | residue (inconsistent depths: χ²/dof 82.0; odd/even depths differ by 26.5σ; odd/even depths differ by 25.6σ (852 and 17 ppm): an eclipsing binary at 141.2618 d?) |
| 40.36047 d | 270.4 | 1.38 | 20.17 | 32 | threshold (inconsistent depths: χ²/dof 54.2; odd/even depths differ by 7.3σ; odd/even depths differ by 4.0σ (366 and 257 ppm): an eclipsing binary at 80.7209 d?; odd/even transits offset by 43.7 min (16.6σ): an eccentric eclipsing binary at 80.7209 d?) |
| 47.0876 d | 265.5 | 1.57 | 19.8 | 31 | alias (inconsistent depths: χ²/dof 66.1; odd/even depths differ by 18.8σ; odd/even depths differ by 18.4σ (509 and 16 ppm): an eclipsing binary at 94.1752 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

