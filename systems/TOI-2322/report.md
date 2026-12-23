# TOI-2322

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 300812741 | 41 | 30 min, 2 min | 497,052 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.77 d in 23 of 41 sectors; 5-95 % range 3.603 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **10.77 d** (TESS).

## TOI-2322 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 83 | folded (SNR 12.2) | — | 0.01476 +0.00068 −0.00062 | 89.24 +0.39 −0.27 | 0.376 +0.119 −0.190 | 28.06 +0.93 −0.90 | 2.896 +0.124 −0.145 | 218 +21 −18 | ok, 83 windows |

TESS: too shallow to time transit by transit; all 109 transits folded at one period: T0 2459685.54408 ± 0.00243, P 11.3071295 ± 0.000035 d, 201 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.300 +0.326 −0.307 g/cm³, every a/R★ from it): Rp/R★ 0.01469 +0.00115 −0.00113, i 89.11 +0.44 −0.37°, b 0.435 +0.174 −0.211, a/R★ 28.15 +0.90 −0.90.

**Transits and velocities in one fit** (47 velocities: HARPS15 · DRS 3.3.6, 15; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 32; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 8.007 m/s, mass < 0.04346 M Jup (95%), e 0.411 +0.386 −0.298 (consistent with zero: under 0.89 at 95%). The catalogue: K 0.84 m/s, 0.00726807 M Jup, e 0. Also fitted as velocity signals: TOI-2322 c (K 6.5 m/s).

![TOI-2322 b folded, TESS](figures/TOI-2322_b_tess_fold.svg)

## TOI-2322 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | folded (SNR 23.4) | — | 0.02636 +0.00067 −0.00065 | 88.87 +0.05 −0.06 | 0.815 +0.015 −0.016 | 41.28 +1.37 −1.43 | 2.340 +0.048 −0.043 | 695 +36 −34 | ok, 47 windows |

TESS: too shallow to time transit by transit; all 64 transits folded at one period: T0 2459684.63370 ± 0.00195, P 20.2255799 ± 0.0000503 d, 565 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.300 +0.326 −0.307 g/cm³, every a/R★ from it): Rp/R★ 0.02633 +0.00088 −0.00082, i 88.89 +0.05 −0.06°, b 0.803 +0.018 −0.019, a/R★ 41.48 +1.33 −1.33.

**Transits and velocities in one fit** (48 velocities: HARPS15 · DRS 3.3.6, 15; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 33; left out as too coarse for this planet: Gaia RVS): K 11.61 +2.18 −2.21 m/s, mass 0.1124 +0.0216 −0.0224 M Jup (35.7 M⊕), e 0.394 +0.100 −0.069, ω 220.1 +308.8 −28.5°. The catalogue: K 5.37 m/s, 0.05694897 M Jup, e 0. Also fitted as velocity signals: TOI-2322 b (K 1.1 m/s).

![TOI-2322 c folded, TESS](figures/TOI-2322_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2322 b, TOI-2322 c subtracted; 494,750 points over 2720.47 d, white noise 1002 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.62176 d | 2700 | 2.46 | 43.4 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 90.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.2σ; odd/even depths differ by 28.7σ (199 and 3963 ppm): an eclipsing binary at 197.2435 d?) |
| 72.83702 d | 2275 | 2.64 | 40.8 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 35, 94.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.0σ; odd/even depths differ by 44.6σ (4709 and 99 ppm): an eclipsing binary at 145.6740 d?) |
| 94.91413 d | 1848 | 2.88 | 38.02 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 97.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.2σ; odd/even depths differ by 33.3σ (3315 and 86 ppm): an eclipsing binary at 189.8283 d?) |
| 81.01926 d | 1905 | 2.48 | 37.29 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 96.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.6σ; odd/even depths differ by 28.3σ (204 and 3139 ppm): an eclipsing binary at 162.0385 d?) |
| 54.31544 d | 1537 | 3.02 | 35.44 | 12 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 47, 98.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.8σ; odd/even depths differ by 39.1σ (3587 and 118 ppm): an eclipsing binary at 108.6309 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

