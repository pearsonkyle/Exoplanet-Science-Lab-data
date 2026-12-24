# Kepler-1749

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159389232 | 5 | 2 min | 81,590 | 2460313 to 2460559 |
| Kepler | kplr009150827 | 17 | 29 min, 59 s | 252,191 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 12.61 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 9.552 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 8.331 mmag (an upper bound).

## Kepler-1749 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 23.5) | — | 0.01997 +0.00048 −0.00052 | 88.87 +0.15 −0.14 | 0.582 +0.048 −0.062 | 29.39 +1.15 −1.12 | 3.178 +0.066 −0.088 | 399 +19 −20 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455676.06254 ± 0.00265, P 14.5341086 ± 0.0000935 d, 372 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 22650 m/s, mass < 229.9 M Jup (95%), e held.

![Kepler-1749 b folded, Kepler](figures/Kepler-1749_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1749 b subtracted; 81,117 points over 246.344 d, white noise 12440 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.442071 d | 4180 | 0.712 | 5.633 | 18 | candidate |
| 10.11565 d | 4753 | 0.662 | 5.369 | 13 | candidate |
| 6.451357 d | 2642 | 1.4 | 5.169 | 18 | candidate |
| 13.14993 d | 4601 | 1.14 | 4.922 | 7 | alias |
| 5.840215 d | 3024 | 0.948 | 4.823 | 18 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1749 b subtracted; 251,445 points over 1426.42 d, white noise 284 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.2846 d | 275.1 | 2.65 | 6.496 | 13 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 7.6σ; another planet's transit or a gap's edge?)) |
| 15.68741 d | 139 | 1.81 | 6.372 | 75 | alias (one transit deviates (epoch 67, 6.5σ; another planet's transit or a gap's edge?)) |
| 8.91086 d | 108.8 | 1.5 | 6.064 | 127 | alias |
| 6.10961 d | 79 | 1.85 | 5.86 | 191 | alias |
| 5.923445 d | 71.13 | 2.05 | 5.688 | 200 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1749 b subtracted; 332,635 points over 5594.69 d, white noise 301.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.65368 d | 318.1 | 3.05 | 7.999 | 14 | threshold (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 10, 8.6σ; another planet's transit or a gap's edge?)) |
| 64.43517 d | 234.8 | 3.28 | 7.144 | 17 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 16, 9.2σ; another planet's transit or a gap's edge?)) |
| 81.28471 d | 270.7 | 2.88 | 6.836 | 15 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 12, 7.9σ; another planet's transit or a gap's edge?)) |
| 60.42031 d | 183.5 | 3.48 | 6.511 | 23 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 17, 7.6σ; another planet's transit or a gap's edge?)) |
| 92.51971 d | 239.7 | 3.69 | 6.448 | 13 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 11, 7.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

