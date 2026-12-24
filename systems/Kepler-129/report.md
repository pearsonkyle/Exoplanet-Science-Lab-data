# Kepler-129

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164999822 | 12 | 30 min, 2 min | 169,280 | 2458683 to 2460559 |
| Kepler | kplr010586004 | 19 | 29 min, 59 s | 332,842 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 12 sectors; 5-95 % range 1.911 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-129 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 59 | 12.3 | 0.01306 +0.00015 −0.00014 | 89.58 +0.29 −0.42 | 0.122 +0.116 −0.085 | 16.55 +0.21 −0.29 | 7.316 +0.058 −0.063 | 171 +4 −4 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 59 times over 3.9 yr; T0 2455625.705549 ± 0.001180, P 15.79193417 ± 4.9e-5 d; χ²ᵣ 1.56, scatter 17.24 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4571 ± 8090 ms/yr (ΔBIC 3.58).

![O − C of Kepler-129 b](figures/Kepler-129_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.347 +0.017 −0.020 g/cm³, every a/R★ from it): Rp/R★ 0.01321 +0.00022 −0.00025, i 89.58 +0.29 −0.39°, b 0.122 +0.110 −0.083, a/R★ 16.59 +0.27 −0.32.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1357 m/s, mass < 18.8 M Jup (95%), e held. The catalogue: K 4.5 m/s, 0.06292704 M Jup, e 0.01.

![Kepler-129 b folded, Kepler](figures/Kepler-129_b_kepler_fold.svg)

## Kepler-129 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 11 | 9.14 | 0.01470 +0.00022 −0.00022 | 89.35 +0.07 −0.06 | 0.577 +0.036 −0.045 | 50.65 +1.75 −1.49 | 10.333 +0.141 −0.121 | 216 +7 −6 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 11 times over 3.6 yr; T0 2455617.190288 ± 0.001740, P 82.20044239 ± 4.1e-4 d; χ²ᵣ 1.054, scatter 9.455 min (median error 9.14 min). No flag.

No period stands out in the O − C.

Period change (not significant): -16730 ± 59800 ms/yr (ΔBIC 2.315).

![O − C of Kepler-129 c](figures/Kepler-129_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.347 +0.017 −0.020 g/cm³, every a/R★ from it): Rp/R★ 0.01467 +0.00023 −0.00022, i 89.33 +0.03 −0.04°, b 0.584 +0.024 −0.023, a/R★ 49.84 +0.81 −0.98.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 924.3 m/s, mass < 22.05 M Jup (95%), e held. The catalogue: K 5.5 m/s, 0.13529313 M Jup, e 0.2.

![Kepler-129 c folded, Kepler](figures/Kepler-129_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-129 b, Kepler-129 c subtracted; 168,531 points over 1875.82 d, white noise 1921 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.66147 d | 1413 | 4.31 | 9.077 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 96.26875 d | 930 | 8.62 | 8.552 | 3 | alias (single event: one transit carries 65% of the SNR²) |
| 60.75206 d | 861 | 5.63 | 7.702 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.7σ (520 and 1685 ppm): an eclipsing binary at 121.5041 d?) |
| 91.12808 d | 858.9 | 5.63 | 7.694 | 3 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 11, -3.9σ; another planet's transit or a gap's edge?)) |
| 79.75914 d | 957.6 | 3.99 | 7.681 | 3 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 20, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (575 and 1752 ppm): an eclipsing binary at 159.5183 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-129 b, Kepler-129 c subtracted; 331,755 points over 1470.43 d, white noise 68.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Listed: 52.79839 d (82.82 ppm, SNR 8.383, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.95373 d | 230 | 0.833 | 10.87 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 16, 19.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 4.9σ (112 and 319 ppm): an eclipsing binary at 173.9075 d?) |
| 94.0449 d | 175.9 | 0.855 | 9.643 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 4.7σ (266 and 87 ppm): an eclipsing binary at 188.0898 d?) |
| 52.79839 d | 82.82 | 2.28 | 8.383 | 17 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 31.8; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (125 and 43 ppm): an eclipsing binary at 105.5968 d?) |
| 78.99813 d | 87.08 | 2.59 | 8.068 | 12 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.6σ (41 and 140 ppm): an eclipsing binary at 157.9963 d?) |
| 27.95993 d | 54.54 | 1.93 | 7.592 | 36 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 52, 17.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-129 b, Kepler-129 c subtracted; 500,300 points over 5605.67 d, white noise 274.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.95245 d | 195.2 | 0.846 | 9.904 | 6 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 4.5σ (99 and 275 ppm): an eclipsing binary at 173.9049 d?) |
| 61.9887 d | 137.5 | 1.19 | 9.065 | 12 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 23, 22.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 3.9σ (187 and 67 ppm): an eclipsing binary at 123.9774 d?) |
| 52.79861 d | 87.41 | 2.09 | 8.703 | 23 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 27, 22.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (128 and 46 ppm): an eclipsing binary at 105.5972 d?) |
| 87.95709 d | 112 | 2.69 | 8.373 | 11 | unstable (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 16, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.7σ (55 and 182 ppm): an eclipsing binary at 175.9142 d?) |
| 50.34209 d | 45.44 | 3.8 | 6.767 | 25 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 29, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (68 and 17 ppm): an eclipsing binary at 100.6842 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

