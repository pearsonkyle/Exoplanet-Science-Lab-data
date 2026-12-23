# Kepler-478

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63289259 | 9 | 30 min, 10 min, 3 min | 44,868 | 2458683 to 2460533 |
| Kepler | kplr009527915 | 24 | 29 min, 59 s | 600,404 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 0 sectors; 5-95 % range 0 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 2.814 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-478 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | 89 | 5.4 | 0.02882 +0.00029 −0.00029 | 88.65 +0.09 −0.10 | 0.664 +0.028 −0.026 | 28.10 +0.81 −0.90 | 2.824 +0.024 −0.023 | 831 +17 −17 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 89 times over 3.9 yr; T0 2455607.214846 ± 0.000445, P 13.22176734 ± 1.5e-5 d; χ²ᵣ 1.661, scatter 6.489 min (median error 5.4 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 516.16 d, half-amplitude 5.555 ± 0.704 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.3e-9.

![O − C of Kepler-478 b](figures/Kepler-478_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 9288 m/s, mass < 102.4 M Jup (95%), e held.

![Kepler-478 b folded, Kepler](figures/Kepler-478_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-478 b subtracted; 44,509 points over 1849.77 d, white noise 11320 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.50896 d | 415500 | 1.15 | 25 | 2 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 13, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (588734 and 322091 ppm): an eclipsing binary at 167.0179 d?) |
| 70.06615 d | 523700 | 1.49 | 22.27 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 23, -4.8σ; another planet's transit or a gap's edge?)) |
| 73.95398 d | 347500 | 0.886 | 17.69 | 1 | alias (1 transit with data) |
| 65.0795 d | 349000 | 0.886 | 17.68 | 1 | alias (1 transit with data) |
| 91.45271 d | 297500 | 1.37 | 16.84 | 3 | alias (single event: one transit carries 88% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-478 b subtracted; 598,939 points over 1459.45 d, white noise 188.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.35678 d | 128.6 | 1.67 | 6.192 | 26 | candidate |
| 4.823064 d | 47.99 | 1.2 | 6.081 | 157 | alias |
| 9.646103 d | 69.61 | 1.07 | 5.956 | 53 | candidate |
| 3.215393 d | 49.49 | 0.687 | 5.823 | 121 | alias |
| 4.520229 d | 60.17 | 0.634 | 5.786 | 84 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-478 b subtracted; 643,686 points over 5568.62 d, white noise 196.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.68996 d | 137 | 1.56 | 5.419 | 21 | alias |
| 21.02146 d | 59.66 | 2.76 | 5.266 | 63 | alias |
| 49.66129 d | 135.2 | 1.2 | 5.248 | 20 | alias |
| 47.51198 d | 101.5 | 1.78 | 5.062 | 31 | alias |
| 37.40824 d | 99.09 | 1.51 | 5.043 | 37 | alias (inconsistent depths: χ²/dof 18.1) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

