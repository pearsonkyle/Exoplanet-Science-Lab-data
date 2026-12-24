# Kepler-496

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137341066 | 2 | 2 min | 36,379 | 2460507 to 2460559 |
| Kepler | kplr005959753 | 18 | 29 min, 59 s | 228,956 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 20.73 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 4.608 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-496 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 61.2) | — | 0.02521 +0.00037 −0.00035 | 89.66 +0.23 −0.30 | 0.122 +0.104 −0.080 | 20.58 +0.37 −0.43 | 3.129 +0.048 −0.044 | 636 +19 −17 | ok, 151 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455693.96172 ± 0.00272, P 8.3086435 ± 0.0000537 d, 671 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-496 b folded, Kepler](figures/Kepler-496_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-496 b subtracted; 36,219 points over 52.6536 d, white noise 22550 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.574377 d | 9190 | 0.231 | 5.521 | 33 | candidate |
| 0.5247599 d | 3897 | 0.427 | 5.424 | 96 | candidate |
| 5.093372 d | 6776 | 1.15 | 5.242 | 11 | candidate |
| 1.049572 d | 5128 | 0.434 | 5.193 | 50 | alias |
| 8.285194 d | 9899 | 0.974 | 5.128 | 6 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-496 b subtracted; 228,393 points over 1459.45 d, white noise 305 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.06171 d | 271.2 | 2.24 | 6.802 | 15 | candidate |
| 94.00812 d | 311 | 2.58 | 6.312 | 9 | candidate |
| 2.368807 d | 91.77 | 0.436 | 5.861 | 51 | candidate |
| 1.336844 d | 57.6 | 0.603 | 5.771 | 90 | alias |
| 5.066516 d | 96.56 | 0.795 | 5.646 | 23 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-496 b subtracted; 264,680 points over 5594.69 d, white noise 304.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.06171 d | 267.6 | 2.29 | 6.748 | 16 | alias |
| 94.01044 d | 294 | 2.8 | 6.239 | 10 | alias |
| 2.368804 d | 90.43 | 0.443 | 5.81 | 72 | alias |
| 1.336843 d | 62.38 | 0.507 | 5.743 | 127 | candidate |
| 4.711779 d | 84.89 | 0.952 | 5.702 | 37 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

