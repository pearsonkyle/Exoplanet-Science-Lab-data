# Kepler-314

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271052158 | 10 | 30 min, 2 min | 163,952 | 2458683 to 2460559 |
| Kepler | kplr006616218 | 13 | 29 min, 59 s | 257,934 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 3.016 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 2.779 mmag (an upper bound).

## Kepler-314 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 101 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 258 | folded (SNR 21) | — | 0.00833 +0.00026 −0.00024 | 88.93 +0.71 −1.01 | 0.158 +0.146 −0.105 | 8.48 +0.21 −0.23 | 2.194 +0.057 −0.061 | 69 +4 −4 | ok, 255 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 279 transits folded at one period: T0 2455694.79943 ± 0.00171, P 2.4610330 ± 0.00000996 d, 75.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.970 +0.196 −0.178 g/cm³, every a/R★ from it): Rp/R★ 0.00771 +0.00059 −0.00048, i 87.47 +1.72 −1.28°, b 0.376 +0.192 −0.254, a/R★ 8.58 +0.28 −0.27.

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 1334 m/s, mass < 8.896 M Jup (95%), e held.

![Kepler-314 b folded, Kepler](figures/Kepler-314_b_kepler_fold.svg)

## Kepler-314 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | folded (SNR 10.6) | — | 0.02752 +0.00181 −0.00162 | 88.33 +0.85 −0.59 | 0.454 +0.146 −0.234 | 15.50 +0.50 −0.51 | 2.713 +0.201 −0.244 | 757 +103 −86 | ok, 42 windows |
| Kepler | 105 | 105 | 3.19 | 0.02636 +0.00027 −0.00028 | 88.26 +0.30 −0.25 | 0.464 +0.051 −0.066 | 15.29 +0.53 −0.45 | 2.727 +0.016 −0.015 | 695 +15 −15 | ok, 105 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459619.37208 ± 0.00238, P 5.9604662 ± 0.0000262 d, 796 ppm in the fold.

**All missions on one line:** 105 times over 3.9 yr; T0 2455858.364528 ± 0.000243, P 5.96040136 ± 4.0e-6 d; χ²ᵣ 1.782, scatter 5.122 min (median error 3.19 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -225.5 ± 655 ms/yr (ΔBIC 4.443).

![O − C of Kepler-314 c](figures/Kepler-314_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.970 +0.196 −0.178 g/cm³, every a/R★ from it): Rp/R★ 0.02621 +0.00037 −0.00038, i 88.43 +0.31 −0.28°, b 0.425 +0.060 −0.073, a/R★ 15.47 +0.50 −0.48.

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 1280 m/s, mass < 11.5 M Jup (95%), e held.

![Kepler-314 c folded, TESS](figures/Kepler-314_c_tess_fold.svg)

![Kepler-314 c folded, Kepler](figures/Kepler-314_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-314 b, Kepler-314 c subtracted; 163,363 points over 1875.84 d, white noise 3336 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.23. Listed: 92.88374 d (3735 ppm, SNR 15.04, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.88374 d | 3735 | 5.49 | 15.04 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.2σ; odd/even depths differ by 12.1σ (1192 and 7284 ppm): an eclipsing binary at 185.7675 d?) |
| 78.9171 d | 3161 | 5.95 | 13.74 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 3.6σ (892 and 3439 ppm): an eclipsing binary at 157.8342 d?) |
| 80.12456 d | 3132 | 5.95 | 13.44 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.7σ; odd/even depths differ by 13.2σ (847 and 7217 ppm): an eclipsing binary at 160.2491 d?) |
| 89.1272 d | 3566 | 3.94 | 12.96 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 10.9σ; another planet's transit or a gap's edge?)) |
| 71.30248 d | 3708 | 3.62 | 12.93 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.1σ; odd/even depths differ by 13.5σ (815 and 8690 ppm): an eclipsing binary at 142.6050 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-314 b, Kepler-314 c subtracted; 256,453 points over 1459.45 d, white noise 83.56 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.35131 d | 137.5 | 7.55 | 10.96 | 7 | candidate (one transit deviates (epoch 7, 2.9σ; another planet's transit or a gap's edge?)) |
| 99.18632 d | 192.9 | 3.24 | 9.484 | 7 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 25.4; odd/even depths differ by 8.3σ; odd/even depths differ by 7.3σ (50 and 355 ppm): an eclipsing binary at 198.3726 d?) |
| 11.88802 d | 35.03 | 9.1 | 8.467 | 55 | alias (inconsistent depths: χ²/dof 3.6) |
| 30.76648 d | 49.64 | 12.7 | 8.063 | 19 | alias (one transit deviates (epoch 8, 4.7σ; another planet's transit or a gap's edge?)) |
| 61.48164 d | 107.4 | 6.93 | 7.999 | 7 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 3, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-314 b, Kepler-314 c subtracted; 419,909 points over 5594.69 d, white noise 417.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Listed: 95.33452 d (105.3 ppm, SNR 12.85, 9 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.33452 d | 105.3 | 13.4 | 12.85 | 9 | candidate (one transit deviates (epoch 7, 3.9σ; another planet's transit or a gap's edge?)) |
| 99.18748 d | 198.4 | 2.98 | 10.87 | 8 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 30.1; odd/even depths differ by 9.4σ; odd/even depths differ by 8.1σ (55 and 357 ppm): an eclipsing binary at 198.3750 d?) |
| 97.8638 d | 216.8 | 2.53 | 10.59 | 9 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 18.8; odd/even depths differ by 7.7σ; odd/even depths differ by 7.4σ (74 and 373 ppm): an eclipsing binary at 195.7276 d?) |
| 61.48076 d | 107.8 | 6.85 | 9.293 | 12 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 3, 4.9σ; another planet's transit or a gap's edge?)) |
| 30.76378 d | 53.3 | 9.22 | 8.669 | 27 | alias (inconsistent depths: χ²/dof 5.1) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

