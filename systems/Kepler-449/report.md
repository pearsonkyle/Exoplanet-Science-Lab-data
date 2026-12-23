# Kepler-449

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270779644 | 10 | 30 min, 2 min | 150,594 | 2458683 to 2460559 |
| Kepler | kplr006528464 | 22 | 29 min, 59 s | 432,950 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 3.486 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-449 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | 81 | 20.8 | 0.00995 +0.00014 −0.00014 | 89.64 +0.25 −0.36 | 0.096 +0.094 −0.066 | 15.27 +0.19 −0.22 | 6.312 +0.073 −0.067 | 99 +3 −3 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 81 times over 3.9 yr; T0 2455637.136145 ± 0.001920, P 12.58227487 ± 6.2e-5 d; χ²ᵣ 1.995, scatter 43.73 min (median error 20.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 7143 ± 9770 ms/yr (ΔBIC 3.328).

![O − C of Kepler-449 b](figures/Kepler-449_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.424 +0.023 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.01039 +0.00019 −0.00020, i 89.64 +0.26 −0.33°, b 0.096 +0.088 −0.068, a/R★ 15.25 +0.27 −0.27.

**Velocities:** no velocities.

![Kepler-449 b folded, Kepler](figures/Kepler-449_b_kepler_fold.svg)

## Kepler-449 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 30 | 13.8 | 0.01211 +0.00017 −0.00018 | 89.39 +0.21 −0.15 | 0.322 +0.074 −0.104 | 30.32 +0.82 −0.77 | 8.135 +0.081 −0.075 | 147 +4 −4 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 7 windows (the model integrates over the longer exposure).

**All missions on one line:** 30 times over 3.9 yr; T0 2455668.497624 ± 0.002430, P 33.67256960 ± 2.0e-4 d; χ²ᵣ 3.215, scatter 24.47 min (median error 13.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2644 ± 30300 ms/yr (ΔBIC 3.377).

![O − C of Kepler-449 c](figures/Kepler-449_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.424 +0.023 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.01220 +0.00021 −0.00022, i 89.23 +0.10 −0.10°, b 0.398 +0.043 −0.047, a/R★ 29.40 +0.52 −0.51.

**Velocities:** no velocities.

![Kepler-449 c folded, Kepler](figures/Kepler-449_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-449 b, Kepler-449 c subtracted; 150,020 points over 1875.84 d, white noise 2261 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.582809 d | 430.1 | 4.75 | 24.38 | 449 | threshold (inconsistent depths: χ²/dof 2.1) |
| 1.16562 d | 461.6 | 4.44 | 18.12 | 226 | alias (inconsistent depths: χ²/dof 2.1; secondary eclipse at phase 0.502, 92% of the transit's depth (SNR 16.4): a companion that bright is a star (eclipsing binary)) |
| 1.748427 d | 457.8 | 4.65 | 14.77 | 152 | alias (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.647, 88% of the transit's depth (SNR 12.9): a companion that bright is a star (eclipsing binary)) |
| 2.331242 d | 543 | 4.15 | 14.31 | 109 | alias (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.259, 78% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 2.913988 d | 493.8 | 4.13 | 11.79 | 90 | alias (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.403, 95% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-449 b, Kepler-449 c subtracted; 431,271 points over 1459.46 d, white noise 54.04 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.65. Listed: 66.79346 d (55.81 ppm, SNR 16.19, 19 transits); 88.39475 d (68.62 ppm, SNR 14.89, 13 transits); 71.70596 d (49.83 ppm, SNR 13.79, 17 transits); 47.79809 d (42.16 ppm, SNR 13.5, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.79346 d | 55.81 | 7.77 | 16.19 | 19 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 86.6; odd/even depths differ by 17.6σ; odd/even depths differ by 16.7σ (120 and 5 ppm): an eclipsing binary at 133.5869 d?) |
| 88.39475 d | 68.62 | 6.68 | 14.89 | 13 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 65.4; odd/even depths differ by 8.8σ; odd/even depths differ by 8.8σ (109 and 28 ppm): an eclipsing binary at 176.7895 d?) |
| 44.52281 d | 43.13 | 7.38 | 14.27 | 27 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 64.4) |
| 93.40283 d | 64.09 | 8.01 | 14.11 | 12 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 63.5; odd/even depths differ by 4.7σ; odd/even depths differ by 4.3σ (82 and 42 ppm): an eclipsing binary at 186.8057 d?) |
| 71.70596 d | 49.83 | 7.98 | 13.79 | 17 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 58.4; odd/even depths differ by 13.1σ; odd/even depths differ by 12.7σ (10 and 101 ppm): an eclipsing binary at 143.4119 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-449 b, Kepler-449 c subtracted; 581,095 points over 5594.69 d, white noise 55.97 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.40187 d | 65.15 | 8.7 | 13.8 | 15 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 49.1; odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (84 and 38 ppm): an eclipsing binary at 186.8037 d?) |
| 4.084099 d | 7.161 | 4.6 | 5.567 | 356 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 3.3) |
| 3.495408 d | 6.997 | 4.03 | 5.41 | 412 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 2.9) |
| 1.165192 d | 4.917 | 2.43 | 5.029 | 1227 | candidate (inconsistent depths: χ²/dof 1.7) |
| 4.664902 d | 13.07 | 1.1 | 4.672 | 153 | alias (one transit deviates (epoch 1195, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

