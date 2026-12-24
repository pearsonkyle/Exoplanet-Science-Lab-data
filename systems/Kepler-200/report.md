# Kepler-200

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120252452 | 8 | 30 min, 2 min | 123,597 | 2458683 to 2460533 |
| Kepler | kplr005941160 | 13 | 29 min, 59 s | 170,771 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 7.995 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-200 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 30.1) | — | 0.01605 +0.00046 −0.00045 | 88.80 +0.49 −0.39 | 0.392 +0.103 −0.153 | 18.64 +0.78 −0.86 | 3.306 +0.093 −0.089 | 258 +15 −14 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 112 transits folded at one period: T0 2455675.02159 ± 0.00283, P 8.5948212 ± 0.000059 d, 260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.653 +0.212 −0.210 g/cm³, every a/R★ from it): Rp/R★ 0.01624 +0.00055 −0.00057, i 88.64 +0.50 −0.36°, b 0.442 +0.099 −0.153, a/R★ 18.62 +0.76 −0.83.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 12170 m/s, mass < 131.2 M Jup (95%), e held.

![Kepler-200 b folded, Kepler](figures/Kepler-200_b_kepler_fold.svg)

## Kepler-200 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 12.3) | — | 0.01809 +0.00149 −0.00133 | 87.36 +0.12 −0.13 | 0.956 +0.008 −0.010 | 20.75 +0.88 −0.90 | 1.324 +0.085 −0.074 | 327 +56 −46 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455674.21915 ± 0.000853, P 10.2221525 ± 0.0000212 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.653 +0.212 −0.210 g/cm³, every a/R★ from it): Rp/R★ 0.01861 +0.00159 −0.00143, i 87.39 +0.12 −0.13°, b 0.954 +0.008 −0.010, a/R★ 20.90 +0.86 −0.93.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 21330 m/s, mass < 261.6 M Jup (95%), e held.

![Kepler-200 c folded, Kepler](figures/Kepler-200_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-200 b, Kepler-200 c subtracted; 123,057 points over 1849.77 d, white noise 8570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.26049 d | 7875 | 2.36 | 7.734 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 69.61344 d | 7875 | 2.36 | 7.734 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 42.14136 d | 6608 | 0.781 | 7.305 | 5 | candidate |
| 58.516 d | 6879 | 1.55 | 7.228 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 74.80573 d | 6486 | 3.05 | 7.093 | 2 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-200 b, Kepler-200 c subtracted; 170,173 points over 1426.42 d, white noise 196.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.28367 d | 127.8 | 3.07 | 5.245 | 13 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 8, 5.5σ; another planet's transit or a gap's edge?)) |
| 100.0062 d | 253 | 1.5 | 5.029 | 6 | candidate (single event: one transit carries 56% of the SNR²) |
| 47.40532 d | 136.5 | 1.77 | 4.785 | 17 | candidate (one transit deviates (epoch 4, 3.3σ; another planet's transit or a gap's edge?)) |
| 63.6003 d | 151.2 | 1.96 | 4.774 | 13 | candidate |
| 81.65907 d | 90.41 | 5.71 | 4.766 | 12 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-200 b, Kepler-200 c subtracted; 293,277 points over 5568.62 d, white noise 206.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.26682 d | 203.4 | 1.3 | 6.302 | 18 | alias |
| 46.25327 d | 171.3 | 1.09 | 4.995 | 9 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 30, 4.0σ; another planet's transit or a gap's edge?)) |
| 87.68175 d | 150.9 | 2.09 | 4.689 | 15 | alias (single event: one transit carries 67% of the SNR²) |
| 78.90998 d | 119.4 | 2.94 | 4.624 | 14 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, 5.2σ; another planet's transit or a gap's edge?)) |
| 100.0008 d | 163.9 | 2.81 | 4.577 | 9 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 6, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

