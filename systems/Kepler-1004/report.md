# Kepler-1004

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28159194 | 11 | 30 min, 10 min, 3 min, 2 min | 109,998 | 2458683 to 2460584 |
| Kepler | kplr011673802 | 19 | 29 min, 59 s | 252,731 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 5.176 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 18 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1004 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.19) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 48.5) | — | 0.01798 +0.00044 −0.00043 | 78.92 +1.42 −1.41 | 0.692 +0.041 −0.054 | 3.60 +0.21 −0.20 | 8.589 +0.130 −0.112 | 323 +16 −15 | ok, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455687.51501 ± 0.0074, P 5.2879099 ± 0.0000922 d, 263 ppm in the fold.

Kepler fit: 107 of 214 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 2005 m/s, mass < 19.28 M Jup (95%), e held.

![Kepler-1004 b folded, Kepler](figures/Kepler-1004_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1004 b subtracted; 109,442 points over 1900.97 d, white noise 3909 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.52502 d | 82020 | 1.04 | 52.81 | 1 | residue (1 transit with data) |
| 78.25526 d | 40340 | 1.04 | 51.47 | 4 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 1196.6; odd/even depths differ by 15.9σ; odd/even depths differ by 14.7σ (32347 and 56104 ppm): an eclipsing binary at 156.5105 d?) |
| 97.80601 d | 38080 | 2.04 | 44.91 | 2 | residue (single event: one transit carries 55% of the SNR²) |
| 59.35274 d | 54880 | 1.04 | 43.74 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.9σ) |
| 87.19185 d | 54470 | 1.04 | 43.06 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -27.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.5σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1004 b subtracted; 251,888 points over 1470.43 d, white noise 186.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.33808 d | 76.64 | 8.73 | 6.836 | 37 | alias (one transit deviates (epoch 46, 4.3σ; another planet's transit or a gap's edge?)) |
| 11.10893 d | 64.81 | 3.28 | 5.816 | 103 | alias |
| 2.293742 d | 35.19 | 2.19 | 5.717 | 484 | alias |
| 3.937468 d | 37.48 | 3.18 | 5.514 | 288 | alias |
| 2.914241 d | 38.49 | 2.16 | 5.479 | 379 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1004 b subtracted; 361,333 points over 5630.8 d, white noise 192.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.22391 d | 92.22 | 3.44 | 4.859 | 38 | alias |
| 20.42035 d | 65.1 | 2.99 | 4.406 | 71 | alias |
| 28.50254 d | 38.06 | 13.2 | 4.313 | 50 | residue |
| 72.60818 d | 73.66 | 7.95 | 4.224 | 18 | candidate (single event: one transit carries 58% of the SNR²) |
| 22.0939 d | 55.36 | 3.55 | 3.899 | 66 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

