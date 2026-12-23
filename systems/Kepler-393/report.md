# Kepler-393

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159580535 | 8 | 30 min, 10 min, 2 min | 77,384 | 2458711 to 2460533 |
| Kepler | kplr008883329 | 24 | 29 min, 59 s | 571,699 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 10.2 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-393 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.4) | — | — | — | — | — | — | — | not run |
| Kepler | 136 | folded (SNR 15.7) | — | 0.00856 +0.00039 −0.00034 | 88.36 +1.12 −1.14 | 0.423 +0.202 −0.280 | 14.63 +1.34 −1.90 | 4.385 +0.160 −0.161 | 73 +7 −6 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 150 transits folded at one period: T0 2455692.46324 ± 0.00396, P 9.1824898 ± 0.0000868 d, 66.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.580 +0.164 −0.165 g/cm³, every a/R★ from it): Rp/R★ 0.00814 +0.00137 −0.00102, i 87.52 +1.50 −1.09°, b 0.592 +0.227 −0.359, a/R★ 13.73 +1.19 −1.45.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 18970 m/s, mass < 260.2 M Jup (95%), e held.

![Kepler-393 b folded, Kepler](figures/Kepler-393_b_kepler_fold.svg)

## Kepler-393 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 12.3) | — | 0.00801 +0.00034 −0.00035 | 88.92 +0.74 −0.87 | 0.361 +0.218 −0.238 | 19.12 +1.36 −2.16 | 5.463 +0.195 −0.184 | 64 +6 −5 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455689.47414 ± 0.0048, P 14.6135342 ± 0.000168 d, 57.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.580 +0.164 −0.165 g/cm³, every a/R★ from it): Rp/R★ 0.00879 +0.00067 −0.00066, i 89.01 +0.68 −0.90°, b 0.330 +0.236 −0.225, a/R★ 18.71 +1.62 −1.98.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 14480 m/s, mass < 225.6 M Jup (95%), e held.

![Kepler-393 c folded, Kepler](figures/Kepler-393_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-393 b, Kepler-393 c subtracted; 76,933 points over 1821.75 d, white noise 7131 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Listed: 86.48658 d (13820 ppm, SNR 15.19, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.48658 d | 13820 | 2.47 | 15.19 | 2 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 5.0σ; another planet's transit or a gap's edge?)) |
| 57.65772 d | 13820 | 2.47 | 15.19 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 30, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (7668 and 20351 ppm): an eclipsing binary at 115.3154 d?) |
| 71.95552 d | 12490 | 3.17 | 14.61 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 9, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (6064 and 18136 ppm): an eclipsing binary at 143.9110 d?) |
| 89.9444 d | 12470 | 3.17 | 14.58 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, -5.2σ; another planet's transit or a gap's edge?)) |
| 99.4852 d | 12220 | 3.17 | 14.03 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (18135 and 5045 ppm): an eclipsing binary at 198.9704 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-393 b, Kepler-393 c subtracted; 569,834 points over 1450.04 d, white noise 127.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.75812 d | 78.34 | 5.4 | 7.042 | 16 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 17, 11.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.2σ (121 and 27 ppm): an eclipsing binary at 155.5162 d?) |
| 96.96221 d | 95.07 | 3.45 | 6.442 | 14 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 14, 8.3σ; another planet's transit or a gap's edge?)) |
| 6.862544 d | 44.64 | 1.11 | 6.289 | 83 | alias |
| 2.596929 d | 21.89 | 1.37 | 5.539 | 401 | candidate |
| 0.7985835 d | 17.7 | 0.596 | 5.368 | 453 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-393 b, Kepler-393 c subtracted; 647,017 points over 5568.63 d, white noise 134.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.063 d | 86.03 | 2.98 | 6.425 | 23 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 20, 8.7σ; another planet's transit or a gap's edge?)) |
| 56.43228 d | 78.37 | 3.51 | 6.408 | 25 | candidate (inconsistent depths: χ²/dof 7.8) |
| 51.86733 d | 53.65 | 5.78 | 6.259 | 28 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 7.5) |
| 32.1843 d | 38.99 | 6.9 | 6.161 | 46 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 41, 7.9σ; another planet's transit or a gap's edge?)) |
| 33.28933 d | 51.67 | 3.74 | 5.881 | 43 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 41, 9.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

