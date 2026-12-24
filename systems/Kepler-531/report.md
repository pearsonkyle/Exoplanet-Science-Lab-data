# Kepler-531

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243272677 | 11 | 30 min, 2 min, 3 min | 161,950 | 2458683 to 2460559 |
| Kepler | kplr011074541 | 17 | 29 min, 59 s | 246,106 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 4.75 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 4.75 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-531 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | 29 | 3.77 | 0.03203 +0.00038 −0.00038 | 89.65 +0.16 −0.11 | 0.314 +0.086 −0.138 | 50.82 +1.76 −1.76 | 4.419 +0.028 −0.028 | 1026 +24 −24 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 29 times over 3.9 yr; T0 2455723.432081 ± 0.001270, P 29.88493174 ± 8.8e-5 d; χ²ᵣ 9.027, scatter 8.999 min (median error 3.77 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 857.62 d, half-amplitude 11.9 ± 0.8 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.19e-8.

![O − C of Kepler-531 b](figures/Kepler-531_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 2472 m/s, mass < 32.25 M Jup (95%), e held.

![Kepler-531 b folded, Kepler](figures/Kepler-531_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-531 b subtracted; 161,199 points over 1875.84 d, white noise 4858 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.67588 d | 26870 | 2.04 | 35.31 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.2σ; odd/even depths differ by 25.7σ (38314 and -296 ppm): an eclipsing binary at 175.3518 d?) |
| 80.19952 d | 15710 | 2.25 | 29.56 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 23, 24.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 8.6σ (16804 and 2638 ppm): an eclipsing binary at 160.3990 d?) |
| 76.93384 d | 14980 | 2.29 | 29.43 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 24, 25.2σ; another planet's transit or a gap's edge?)) |
| 76.0597 d | 13400 | 2.48 | 27.48 | 3 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 551.2; odd/even depths differ by 6.4σ (1933 and 13454 ppm): an eclipsing binary at 152.1194 d?) |
| 63.48487 d | 10970 | 3.47 | 27.42 | 3 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 580.4; odd/even depths differ by 6.9σ; odd/even depths differ by 7.0σ (12150 and 4295 ppm): an eclipsing binary at 126.9697 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-531 b subtracted; 245,282 points over 1470.43 d, white noise 126.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.95655 d | 186.1 | 1.31 | 8.158 | 8 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.4σ (290 and 88 ppm): an eclipsing binary at 113.9131 d?) |
| 91.37334 d | 149 | 1.97 | 7.331 | 12 | alias (one transit deviates (epoch 9, 4.1σ; another planet's transit or a gap's edge?)) |
| 14.23867 d | 60.43 | 2.11 | 7.266 | 65 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 103, 12.4σ; another planet's transit or a gap's edge?)) |
| 18.35549 d | 94.97 | 0.903 | 6.924 | 9 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 80, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ) |
| 23.75482 d | 72.8 | 2.13 | 6.835 | 39 | candidate (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 61, 8.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-531 b subtracted; 406,538 points over 5605.67 d, white noise 133.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.79416 d | 93.93 | 1.92 | 5.86 | 24 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 23, 6.1σ; another planet's transit or a gap's edge?)) |
| 52.86743 d | 96.55 | 1.51 | 5.249 | 21 | alias (one transit deviates (epoch 105, 5.9σ; another planet's transit or a gap's edge?)) |
| 30.84001 d | 63.66 | 1.98 | 5.244 | 41 | residue (one transit deviates (epoch 28, 4.6σ; another planet's transit or a gap's edge?)) |
| 27.8293 d | 98.97 | 0.784 | 5.167 | 14 | alias (one transit deviates (epoch 200, 6.1σ; another planet's transit or a gap's edge?)) |
| 32.36838 d | 83.06 | 1.43 | 5.164 | 29 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

