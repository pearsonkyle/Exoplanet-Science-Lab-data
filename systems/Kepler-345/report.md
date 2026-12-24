# Kepler-345

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271546191 | 8 | 30 min, 10 min, 2 min | 83,175 | 2458683 to 2460559 |
| Kepler | kplr009412760 | 25 | 29 min, 59 s | 577,861 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 11.46 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.937 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.528 mmag (an upper bound).

## Kepler-345 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 11.6) | — | 0.01114 +0.00060 −0.00056 | 88.19 +0.23 −0.21 | 0.692 +0.056 −0.065 | 21.88 +1.08 −0.87 | 1.918 +0.093 −0.148 | 124 +14 −12 | ok, 169 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 184 transits folded at one period: T0 2455697.54061 ± 0.00161, P 7.4156047 ± 0.0000283 d, 108 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.574 +0.529 −0.485 g/cm³, every a/R★ from it): Rp/R★ 0.01051 +0.00181 −0.00166, i 88.29 +1.03 −0.47°, b 0.658 +0.163 −0.406, a/R★ 21.82 +1.03 −1.04.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 10170 m/s, mass < 75.81 M Jup (95%), e held.

![Kepler-345 b folded, Kepler](figures/Kepler-345_b_kepler_fold.svg)

## Kepler-345 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 131 | folded (SNR 27.3) | — | 0.02193 +0.00069 −0.00070 | 88.04 +0.12 −0.12 | 0.872 +0.016 −0.018 | 25.47 +1.24 −1.06 | 1.498 +0.054 −0.048 | 481 +31 −30 | ok, 131 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 146 transits folded at one period: T0 2455693.21369 ± 0.00119, P 9.3874261 ± 0.0000264 d, 331 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.574 +0.529 −0.485 g/cm³, every a/R★ from it): Rp/R★ 0.02110 +0.00097 −0.00095, i 88.03 +0.12 −0.13°, b 0.877 +0.018 −0.021, a/R★ 25.54 +1.20 −1.21.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 3422 m/s, mass < 26.19 M Jup (95%), e held.

![Kepler-345 c folded, Kepler](figures/Kepler-345_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-345 b, Kepler-345 c subtracted; 82,773 points over 1875.84 d, white noise 6681 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.23. Listed: 76.95129 d (17450 ppm, SNR 12.06, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.95129 d | 17450 | 1.1 | 12.06 | 2 | threshold (single event: one transit carries 58% of the SNR²) |
| 57.71346 d | 17450 | 1.1 | 12.06 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 46.1696 d | 9347 | 1.82 | 10.49 | 4 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 35, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (16158 and 6931 ppm): an eclipsing binary at 92.3392 d?) |
| 68.69051 d | 11120 | 1.98 | 10.29 | 3 | candidate (single event: one transit carries 75% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.6σ (16160 and 8015 ppm): an eclipsing binary at 137.3810 d?) |
| 94.30913 d | 16240 | 1.67 | 10.12 | 2 | alias (single event: one transit carries 85% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-345 b, Kepler-345 c subtracted; 575,905 points over 1459.46 d, white noise 188.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.88966 d | 93.94 | 7.22 | 8.734 | 26 | threshold (inconsistent depths: χ²/dof 5.6) |
| 79.79121 d | 128.5 | 6.24 | 8.489 | 16 | threshold (inconsistent depths: χ²/dof 5.0; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (65 and 210 ppm): an eclipsing binary at 159.5824 d?) |
| 68.58138 d | 88.61 | 10.7 | 7.963 | 17 | threshold (inconsistent depths: χ²/dof 6.9) |
| 11.34711 d | 82.58 | 1.63 | 6.746 | 105 | alias |
| 6.447052 d | 24.21 | 6.29 | 5.798 | 197 | candidate (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-345 b, Kepler-345 c subtracted; 658,989 points over 5594.69 d, white noise 202.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.79236 d | 149.7 | 4.88 | 8.52 | 17 | alias (one transit deviates (epoch 2, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (70 and 250 ppm): an eclipsing binary at 159.5847 d?) |
| 51.88438 d | 95.71 | 6.65 | 8.491 | 29 | candidate (inconsistent depths: χ²/dof 5.8) |
| 47.24866 d | 115.4 | 2.44 | 6.062 | 32 | candidate |
| 40.72721 d | 141.1 | 1.35 | 5.711 | 29 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 32, 9.3σ; another planet's transit or a gap's edge?)) |
| 44.08148 d | 87.07 | 3.41 | 5.698 | 33 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

