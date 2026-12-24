# Kepler-602

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272180918 | 4 | 2 min | 74,217 | 2460313 to 2460559 |
| Kepler | kplr006707833 | 18 | 29 min, 59 s | 197,685 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 18.17 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-602 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 27.1) | — | 0.01571 +0.00035 −0.00035 | 89.28 +0.48 −0.44 | 0.247 +0.137 −0.161 | 19.75 +0.58 −0.87 | 5.814 +0.100 −0.090 | 247 +11 −11 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455696.43327 ± 0.00512, P 15.2846816 ± 0.000186 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 29150 m/s, mass < 455 M Jup (95%), e held.

![Kepler-602 b folded, Kepler](figures/Kepler-602_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-602 b subtracted; 73,889 points over 246.344 d, white noise 20380 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.698505 d | 5460 | 0.714 | 5.777 | 26 | alias |
| 1.84924 d | 3627 | 0.727 | 5.674 | 56 | candidate |
| 1.127502 d | 3638 | 0.433 | 5.623 | 92 | candidate |
| 1.40763 d | 3344 | 0.618 | 5.514 | 74 | candidate |
| 0.877267 d | 2667 | 0.593 | 5.468 | 118 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-602 b subtracted; 197,195 points over 1459.45 d, white noise 240.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.44682 d | 128.3 | 0.853 | 5.8 | 7 | unstable |
| 33.04741 d | 99.26 | 2.96 | 5.752 | 40 | candidate |
| 21.4652 d | 125.3 | 1.27 | 5.723 | 39 | alias |
| 13.5536 d | 109.4 | 1.01 | 5.707 | 14 | candidate |
| 4.815382 d | 63.05 | 0.916 | 5.218 | 21 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-602 b subtracted; 271,125 points over 5594.7 d, white noise 241.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.44658 d | 121.1 | 1.04 | 5.831 | 43 | alias |
| 33.04699 d | 99.64 | 2.96 | 5.777 | 42 | alias |
| 13.55361 d | 109.1 | 1.01 | 5.686 | 22 | alias |
| 4.815398 d | 63.22 | 0.916 | 5.212 | 40 | candidate |
| 5.138727 d | 62.21 | 0.938 | 5.056 | 40 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

