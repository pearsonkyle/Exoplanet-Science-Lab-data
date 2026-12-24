# Kepler-638

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120420633 | 8 | 30 min, 2 min | 107,021 | 2458683 to 2460533 |
| Kepler | kplr006267535 | 17 | 29 min, 59 s | 260,468 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 6.135 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-638 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 160 | folded (SNR 48) | — | 0.01342 +0.00030 −0.00032 | 85.78 +1.05 −0.90 | 0.455 +0.075 −0.099 | 6.20 +0.29 −0.26 | 6.815 +0.117 −0.112 | 180 +8 −8 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 176 transits folded at one period: T0 2455672.35566 ± 0.00602, P 6.0797164 ± 0.0000883 d, 173 ppm in the fold.

Kepler fit: 80 of 160 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 5235 m/s, mass < 44.92 M Jup (95%), e held.

![Kepler-638 b folded, Kepler](figures/Kepler-638_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-638 b subtracted; 106,586 points over 1849.77 d, white noise 6514 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.64. Listed: 48.85241 d (6439 ppm, SNR 10.64, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.68242 d | 22150 | 2.63 | 15.39 | 1 |  (1 transit with data) |
| 86.34932 d | 10210 | 2.03 | 11.77 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.5σ; odd/even depths differ by 10.5σ (23384 and 3852 ppm): an eclipsing binary at 172.6986 d?) |
| 97.7021 d | 9397 | 2.03 | 11.44 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 9.1σ; another planet's transit or a gap's edge?)) |
| 90.42367 d | 6124 | 5.14 | 11.37 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, 8.4σ; another planet's transit or a gap's edge?)) |
| 72.33998 d | 6363 | 4.74 | 11.31 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 4, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-638 b subtracted; 259,723 points over 1437.38 d, white noise 154.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.41122 d | 62.53 | 4.35 | 5.237 | 23 | alias |
| 29.56257 d | 68.35 | 2.96 | 4.964 | 27 | alias |
| 9.850227 d | 55.9 | 1.16 | 4.745 | 41 | candidate |
| 73.81888 d | 144.4 | 0.946 | 4.584 | 3 | candidate |
| 67.89395 d | 115.6 | 1.85 | 4.541 | 13 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 2, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-638 b subtracted; 366,400 points over 5579.6 d, white noise 162 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.61941 d | 78.48 | 5.06 | 6.21 | 22 | candidate |
| 88.75435 d | 113.8 | 3.09 | 5.537 | 14 | candidate |
| 89.76365 d | 179.6 | 1.27 | 5.261 | 9 | alias (single event: one transit carries 54% of the SNR²) |
| 29.23211 d | 44.69 | 5.43 | 4.908 | 39 | alias |
| 39.00295 d | 55.34 | 3.98 | 4.775 | 31 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

