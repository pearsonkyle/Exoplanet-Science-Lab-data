# Kepler-525

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272279290 | 9 | 30 min, 2 min | 126,167 | 2458683 to 2460559 |
| Kepler | kplr010285631 | 16 | 29 min, 59 s | 172,324 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 6.55 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-525 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 47 | 15 | 0.02020 +0.00033 −0.00032 | 86.82 +0.21 −0.22 | 0.774 +0.021 −0.023 | 13.96 +0.55 −0.55 | 6.799 +0.085 −0.086 | 408 +13 −13 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455601.723373 ± 0.001370, P 18.68404880 ± 6.2e-5 d; χ²ᵣ 0.9003, scatter 15.82 min (median error 15 min). No flag.

No period stands out in the O − C.

Period change (not significant): 875.9 ± 10100 ms/yr (ΔBIC 3.843).

![O − C of Kepler-525 b](figures/Kepler-525_b_oc.svg)

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 7440 m/s, mass < 102.9 M Jup (95%), e held.

![Kepler-525 b folded, Kepler](figures/Kepler-525_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-525 b subtracted; 125,643 points over 1875.84 d, white noise 6850 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.63327 d | 4123 | 8.6 | 10.26 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 76.67911 d | 4123 | 8.6 | 10.26 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 80.19248 d | 3530 | 11.1 | 9.219 | 2 | candidate (single event: one transit carries 94% of the SNR²) |
| 96.1854 d | 3565 | 7.25 | 8.741 | 3 | alias (single event: one transit carries 89% of the SNR²) |
| 63.70494 d | 3152 | 6.14 | 8.714 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 26, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (4432 and 1972 ppm): an eclipsing binary at 127.4099 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-525 b subtracted; 171,921 points over 1470.42 d, white noise 148.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.52302 d | 111.5 | 1.09 | 8.97 | 29 | alias |
| 5.261459 d | 65.03 | 1.18 | 7.625 | 76 | alias (odd/even depths differ by 3.8σ; odd/even depths differ by 4.6σ (107 and 27 ppm): an eclipsing binary at 10.5229 d?) |
| 79.42433 d | 121.4 | 3.2 | 6.076 | 12 | candidate |
| 30.56314 d | 83.68 | 2.04 | 5.342 | 33 | alias |
| 18.13008 d | 72.47 | 1.46 | 4.999 | 50 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-525 b subtracted; 297,564 points over 5605.67 d, white noise 150.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.39918 d | 160 | 1.8 | 5.837 | 14 | alias |
| 84.71806 d | 66.23 | 6.77 | 5.278 | 16 | alias (one transit deviates (epoch 65, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (105 and 28 ppm): an eclipsing binary at 169.4361 d?) |
| 92.61865 d | 80.43 | 5.22 | 5.155 | 16 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 11, 4.0σ; another planet's transit or a gap's edge?)) |
| 49.39836 d | 63.04 | 4.6 | 4.873 | 23 | alias |
| 93.67029 d | 99.19 | 4.45 | 4.838 | 11 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 1, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

