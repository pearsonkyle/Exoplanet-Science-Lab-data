# Kepler-973

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267747398 | 13 | 30 min, 2 min, 3 min | 176,739 | 2458683 to 2460559 |
| Kepler | kplr011760231 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 4.626 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 1.789 mmag (an upper bound). ZTF r: 2.903 d in 1 of 9 seasons (not reliable), rms beyond its errors 7.264 mmag (an upper bound).

## Kepler-973 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | 28 | 5.69 | 0.02631 +0.00052 −0.00051 | 89.28 +0.03 −0.03 | 0.868 +0.009 −0.011 | 69.39 +2.08 −1.98 | 2.997 +0.048 −0.050 | 692 +28 −27 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 28 times over 3.9 yr; T0 2455665.920959 ± 0.001090, P 49.60768728 ± 1.3e-4 d; χ²ᵣ 2.178, scatter 8.448 min (median error 5.69 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 2253 ± 21500 ms/yr (ΔBIC 3.308).

![O − C of Kepler-973 b](figures/Kepler-973_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 5683 m/s, mass < 99.36 M Jup (95%), e held.

![Kepler-973 b folded, Kepler](figures/Kepler-973_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-973 b subtracted; 175,881 points over 1875.84 d, white noise 4710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.71539 d | 10040 | 1.38 | 10.76 | 2 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?)) |
| 77.0759 d | 5535 | 2.77 | 10.48 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 14, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (2828 and 10597 ppm): an eclipsing binary at 154.1518 d?) |
| 95.36218 d | 5029 | 4.2 | 10.02 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 12, 5.0σ; another planet's transit or a gap's edge?)) |
| 57.77492 d | 4562 | 3.29 | 9.616 | 3 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 19, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (9534 and 2233 ppm): an eclipsing binary at 115.5498 d?) |
| 92.93394 d | 5747 | 1.53 | 9.191 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 12, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (2145 and 9810 ppm): an eclipsing binary at 185.8679 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-973 b subtracted; 65,045 points over 1470.42 d, white noise 126.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.67254 d | 58.85 | 1.22 | 6.37 | 44 | candidate |
| 10.98827 d | 42.57 | 1.8 | 6.337 | 121 | candidate |
| 16.30503 d | 62.53 | 1.26 | 6.228 | 41 | candidate |
| 9.869044 d | 56.86 | 0.798 | 6.073 | 0 |  (0 transits with data) |
| 13.92051 d | 35.33 | 3.06 | 6.011 | 95 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-973 b subtracted; 240,952 points over 5605.67 d, white noise 132.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.64031 d | 99.89 | 2.34 | 6.12 | 22 | candidate |
| 57.79022 d | 73.79 | 2.27 | 5.353 | 28 | alias |
| 40.02439 d | 65 | 2 | 5.348 | 40 | alias |
| 40.46128 d | 48.41 | 3.56 | 5.154 | 41 | alias |
| 54.01889 d | 54.36 | 2.82 | 4.799 | 33 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

