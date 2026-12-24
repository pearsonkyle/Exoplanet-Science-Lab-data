# Kepler-533

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26962715 | 11 | 30 min, 10 min, 3 min, 2 min | 96,117 | 2458683 to 2460559 |
| Kepler | kplr011194032 | 18 | 29 min, 59 s | 221,462 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.664 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 3.735 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-533 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 41 | 2.97 | 0.03777 +0.00051 −0.00043 | 89.77 +0.15 −0.14 | 0.204 +0.112 −0.132 | 50.12 +0.97 −1.47 | 4.417 +0.040 −0.039 | 1427 +39 −32 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 41 times over 3.8 yr; T0 2455704.631864 ± 0.000371, P 28.51120000 ± 2.5e-5 d; χ²ᵣ 1.3, scatter 3.586 min (median error 2.97 min). No flag.

No period stands out in the O − C.

Period change (not significant): -877.8 ± 4160 ms/yr (ΔBIC 3.656).

![O − C of Kepler-533 b](figures/Kepler-533_b_oc.svg)

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 6725 m/s, mass < 92.63 M Jup (95%), e held.

![Kepler-533 b folded, Kepler](figures/Kepler-533_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-533 b subtracted; 95,607 points over 1875.84 d, white noise 6669 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.70511 d | 81180 | 0.247 | 20.68 | 0 | alias (0 transits with data) |
| 94.66331 d | 79800 | 0.272 | 20.49 | 0 | alias (0 transits with data) |
| 47.72386 d | 78900 | 0.272 | 20.23 | 0 | alias (0 transits with data) |
| 81.62788 d | 76650 | 0.272 | 19.93 | 0 | alias (0 transits with data) |
| 54.017 d | 77690 | 0.247 | 19.81 | 0 | alias (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-533 b subtracted; 220,845 points over 1459.45 d, white noise 171.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.17423 d | 115.2 | 0.916 | 6.868 | 6 | candidate |
| 86.35618 d | 113.4 | 4.55 | 6.753 | 14 | alias |
| 7.41023 d | 61.18 | 1.3 | 6.587 | 111 | candidate (inconsistent depths: χ²/dof 1.6) |
| 11.14826 d | 89.7 | 0.863 | 6.404 | 9 | alias (one transit deviates (epoch 43, 5.5σ; another planet's transit or a gap's edge?)) |
| 19.39391 d | 64.54 | 2.76 | 6.392 | 63 | alias (one transit deviates (epoch 32, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-533 b subtracted; 316,482 points over 5594.69 d, white noise 174.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.05877 d | 139.5 | 1.73 | 6.997 | 32 | candidate (one transit deviates (epoch 12, 3.6σ; another planet's transit or a gap's edge?)) |
| 72.48362 d | 174.5 | 1.36 | 6.127 | 17 | candidate |
| 82.44669 d | 179.1 | 1.44 | 5.986 | 15 | alias |
| 74.50722 d | 135.1 | 1.92 | 5.728 | 20 | candidate |
| 79.27882 d | 152.6 | 1.53 | 5.689 | 21 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

