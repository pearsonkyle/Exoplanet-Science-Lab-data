# Kepler-755

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239227652 | 8 | 30 min, 10 min, 2 min | 83,494 | 2458683 to 2460559 |
| Kepler | kplr005809890 | 22 | 29 min, 59 s | 456,854 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 12.21 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 10.42 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 11.06 mmag (an upper bound).

## Kepler-755 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 161 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 1008 | folded (SNR 64.3) | — | 0.01684 +0.00037 −0.00040 | 85.75 +0.91 −0.78 | 0.448 +0.066 −0.087 | 6.02 +0.20 −0.19 | 1.479 +0.032 −0.026 | 284 +13 −13 | ok, 503 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1075 transits folded at one period: T0 2455694.80195 ± 0.00129, P 1.2690892 ± 0.00000389 d, 285 ppm in the fold.

Kepler fit: 503 of 1005 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.529 +0.226 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.01554 +0.00063 −0.00055, i 87.72 +1.58 −1.56°, b 0.240 +0.155 −0.167, a/R★ 5.99 +0.17 −0.17.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 31510 m/s, mass < 170.5 M Jup (95%), e held.

![Kepler-755 b folded, Kepler](figures/Kepler-755_b_kepler_fold.svg)

## Kepler-755 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 4.74) | — | — | — | — | — | — | — | not run |
| Kepler | 446 | folded (SNR 35.2) | — | 0.01645 +0.00036 −0.00031 | 85.71 +0.24 −0.24 | 0.771 +0.022 −0.024 | 10.29 +0.33 −0.32 | 1.406 +0.037 −0.030 | 271 +12 −10 | ok, 445 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 480 transits folded at one period: T0 2455694.34543 ± 0.00118, P 2.8531363 ± 0.00000797 d, 236 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.529 +0.226 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.01591 +0.00069 −0.00069, i 85.77 +0.30 −0.26°, b 0.761 +0.030 −0.042, a/R★ 10.29 +0.30 −0.29.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 26020 m/s, mass < 182.1 M Jup (95%), e held.

![Kepler-755 c folded, Kepler](figures/Kepler-755_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-755 b, Kepler-755 c subtracted; 83,113 points over 1875.84 d, white noise 8089 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.81208 d | 134900 | 4.75 | 42.45 | 1 | residue (1 transit with data) |
| 82.37537 d | 150500 | 2.77 | 33.59 | 1 |  (1 transit with data) |
| 89.88546 d | 42050 | 4.7 | 25.5 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.8σ; another planet's transit or a gap's edge?)) |
| 98.83642 d | 40550 | 4.7 | 24.62 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 30.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.4σ; odd/even depths differ by 35.6σ (5660 and 137081 ppm): an eclipsing binary at 197.6728 d?) |
| 94.15839 d | 32220 | 4.7 | 21.97 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 33.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-755 b, Kepler-755 c subtracted; 455,821 points over 1459.45 d, white noise 192 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.92885 d | 67.72 | 8.07 | 6.556 | 25 | alias (one transit deviates (epoch 14, 4.6σ; another planet's transit or a gap's edge?)) |
| 31.84465 d | 86.28 | 3.72 | 6.317 | 42 | alias (one transit deviates (epoch 25, 3.8σ; another planet's transit or a gap's edge?)) |
| 9.745386 d | 32.99 | 5.77 | 5.779 | 132 | alias |
| 2.763124 d | 28.86 | 2.11 | 5.484 | 465 | alias (one transit deviates (epoch 299, 4.4σ; another planet's transit or a gap's edge?)) |
| 0.6463769 d | 29.82 | 0.387 | 5.051 | 432 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-755 b, Kepler-755 c subtracted; 539,097 points over 5594.7 d, white noise 196 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.78703 d | 142 | 2.32 | 5.973 | 25 | candidate |
| 97.94643 d | 162.1 | 2.71 | 5.465 | 14 | alias |
| 99.70205 d | 147.5 | 2.73 | 5.407 | 15 | alias |
| 96.65568 d | 70.02 | 8.79 | 5.12 | 15 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 3, 5.5σ; another planet's transit or a gap's edge?)) |
| 34.92299 d | 74.32 | 3.54 | 5.022 | 42 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

