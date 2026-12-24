# Kepler-999

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269032792 | 8 | 30 min, 2 min | 110,465 | 2458683 to 2460559 |
| Kepler | kplr009549648 | 19 | 29 min, 59 s | 191,394 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 2.788 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.905 mmag (an upper bound).

## Kepler-999 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 4.53) | — | — | — | — | — | — | — | not run |
| Kepler | 210 | folded (SNR 34.3) | — | 0.01563 +0.00071 −0.00060 | 84.19 +0.27 −0.36 | 0.948 +0.006 −0.007 | 9.36 +0.40 −0.48 | 1.792 +0.054 −0.051 | 244 +23 −18 | ok, not converged, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 228 transits folded at one period: T0 2455688.90470 ± 0.00132, P 5.9918680 ± 0.0000187 d, 170 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 1698 m/s, mass < 18.67 M Jup (95%), e held.

![Kepler-999 b folded, Kepler](figures/Kepler-999_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-999 b subtracted; 110,004 points over 1875.82 d, white noise 2912 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9249974 d | 143.5 | 4.22 | 6.457 | 224 | candidate |
| 83.73187 d | 1518 | 4.79 | 6.424 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 79.54528 d | 1517 | 4.79 | 6.405 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 88.42667 d | 1253 | 4.42 | 6.403 | 3 | candidate |
| 58.95111 d | 1253 | 4.42 | 6.403 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-999 b subtracted; 190,907 points over 1470.42 d, white noise 86.67 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.440889 d | 16.05 | 12.5 | 6.765 | 171 | alias |
| 2.480216 d | 8.359 | 14.5 | 6.627 | 518 | alias |
| 22.32437 d | 29.72 | 9.14 | 6.268 | 57 | alias |
| 98.16488 d | 83.6 | 3.76 | 6.044 | 13 | alias |
| 4.904839 d | 16.26 | 4.02 | 5.297 | 257 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-999 b subtracted; 300,957 points over 5605.67 d, white noise 88.05 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.440904 d | 18.11 | 9.15 | 6.761 | 201 | alias |
| 2.480099 d | 11.32 | 6.38 | 6.314 | 596 | variability |
| 93.68891 d | 82.29 | 4.01 | 6.231 | 17 | alias (one transit deviates (epoch 7, 3.7σ; another planet's transit or a gap's edge?)) |
| 98.16537 d | 84.68 | 3.74 | 6.183 | 16 | alias |
| 14.88371 d | 19.97 | 10.4 | 5.657 | 101 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

