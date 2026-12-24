# Kepler-784

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272078218 | 10 | 30 min, 2 min | 145,386 | 2458683 to 2460559 |
| Kepler | kplr010350571 | 15 | 29 min, 59 s | 127,138 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 5.473 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-784 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 9.41) | — | 0.00839 +0.00049 −0.00054 | 87.10 +0.33 −0.29 | 0.728 +0.053 −0.066 | 14.36 +0.63 −0.59 | 11.777 +0.899 −0.948 | 70 +8 −9 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455702.67943 ± 0.00931, P 31.5922934 ± 0.000693 d, 70.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.057 +0.008 −0.007 g/cm³, every a/R★ from it): Rp/R★ 0.00915 +0.00110 −0.00088, i 86.67 +0.35 −0.30°, b 0.830 +0.066 −0.059, a/R★ 14.44 +0.62 −0.58.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 11300 m/s, mass < 198.9 M Jup (95%), e held.

![Kepler-784 b folded, Kepler](figures/Kepler-784_b_kepler_fold.svg)

## Kepler-784 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 13) | — | 0.00858 +0.00034 −0.00035 | 86.11 +0.50 −0.44 | 0.649 +0.052 −0.059 | 9.58 +0.44 −0.38 | 10.607 +0.386 −0.442 | 74 +6 −6 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 63 transits folded at one period: T0 2455687.26235 ± 0.00837, P 17.1571634 ± 0.000339 d, 67.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.057 +0.008 −0.007 g/cm³, every a/R★ from it): Rp/R★ 0.00813 +0.00064 −0.00052, i 86.05 +0.65 −0.67°, b 0.653 +0.113 −0.084, a/R★ 9.61 +0.41 −0.39.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 7079 m/s, mass < 95.95 M Jup (95%), e held.

![Kepler-784 c folded, Kepler](figures/Kepler-784_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-784 b, Kepler-784 c subtracted; 144,547 points over 1875.84 d, white noise 5715 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.93296 d | 2171 | 8.96 | 7.397 | 3 | candidate |
| 74.29658 d | 7584 | 1.49 | 7.216 | 2 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |
| 87.61692 d | 2541 | 5.89 | 7.182 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |
| 65.88807 d | 3663 | 5.89 | 7.115 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |
| 75.12582 d | 2884 | 2.51 | 6.532 | 4 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-784 b, Kepler-784 c subtracted; 126,588 points over 1470.43 d, white noise 136 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.0967 d | 92.7 | 8.67 | 6.767 | 9 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 10, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (21 and 130 ppm): an eclipsing binary at 194.1934 d?) |
| 59.98874 d | 64.88 | 9.2 | 6.696 | 16 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 17, 5.5σ; another planet's transit or a gap's edge?)) |
| 95.07176 d | 126 | 4.31 | 6.26 | 10 | candidate (one transit deviates (epoch 10, 4.0σ; another planet's transit or a gap's edge?)) |
| 38.84794 d | 52.18 | 8.04 | 6.204 | 25 | alias (one transit deviates (epoch 26, 5.4σ; another planet's transit or a gap's edge?)) |
| 74.23513 d | 219 | 0.939 | 6.073 | 1 |  (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-784 b, Kepler-784 c subtracted; 271,254 points over 5605.67 d, white noise 141.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.99109 d | 67.14 | 8.68 | 6.993 | 20 | alias (one transit deviates (epoch 17, 5.4σ; another planet's transit or a gap's edge?)) |
| 38.84727 d | 51.89 | 8.12 | 6.462 | 31 | candidate (one transit deviates (epoch 26, 5.4σ; another planet's transit or a gap's edge?)) |
| 95.07154 d | 117.7 | 4.3 | 6.117 | 14 | alias (one transit deviates (epoch 10, 4.0σ; another planet's transit or a gap's edge?)) |
| 35.06976 d | 55.49 | 6.05 | 5.895 | 34 | alias |
| 84.28996 d | 75.73 | 5.95 | 5.542 | 16 | alias (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

