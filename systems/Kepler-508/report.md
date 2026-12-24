# Kepler-508

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271671025 | 10 | 2 min | 182,794 | 2458683 to 2460559 |
| Kepler | kplr007375348 | 19 | 29 min, 59 s | 229,422 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 1.888 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-508 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.61) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | 47 | 10.7 | 0.01164 +0.00017 −0.00017 | 89.20 +0.19 −0.15 | 0.435 +0.065 −0.091 | 31.42 +1.31 −1.22 | 5.624 +0.069 −0.062 | 136 +4 −4 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455662.539278 ± 0.001130, P 25.30888824 ± 6.8e-5 d; χ²ᵣ 1.157, scatter 13.65 min (median error 10.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5624 ± 11700 ms/yr (ΔBIC 3.58).

![O − C of Kepler-508 b](figures/Kepler-508_b_oc.svg)

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 796 m/s, mass < 12.55 M Jup (95%), e held.

![Kepler-508 b folded, Kepler](figures/Kepler-508_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-508 b subtracted; 182,184 points over 1875.85 d, white noise 2136 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.604548 d | 298.5 | 0.878 | 5.992 | 98 | candidate |
| 37.36074 d | 793.3 | 1.78 | 5.641 | 6 | candidate |
| 61.48681 d | 1011 | 1.95 | 5.213 | 3 | candidate |
| 3.00535 d | 160.4 | 2.46 | 5.051 | 86 | candidate |
| 9.833887 d | 627.7 | 0.568 | 5.029 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-508 b subtracted; 228,872 points over 1470.42 d, white noise 53.17 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Listed: 47.74325 d (77 ppm, SNR 13.74, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.74325 d | 77 | 2.74 | 13.74 | 22 | threshold |
| 95.48643 d | 82.78 | 2.68 | 10.72 | 12 | alias (secondary eclipse at phase 0.500, 80% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 23.8717 d | 32.47 | 2.66 | 8.614 | 50 | alias (inconsistent depths: χ²/dof 3.3; odd/even depths differ by 10.6σ; odd/even depths differ by 10.0σ (77 and 1 ppm): an eclipsing binary at 47.7434 d?) |
| 9.548903 d | 16.95 | 2.94 | 7.53 | 127 | alias (inconsistent depths: χ²/dof 2.1) |
| 15.91458 d | 20.12 | 3.2 | 7.12 | 75 | alias (inconsistent depths: χ²/dof 2.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-508 b subtracted; 411,077 points over 5605.67 d, white noise 54.69 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Listed: 47.74367 d (82.24 ppm, SNR 13.89, 26 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.74367 d | 82.24 | 2.41 | 13.89 | 26 | threshold |
| 95.48626 d | 80.85 | 2.91 | 10.81 | 13 | alias (secondary eclipse at phase 0.500, 82% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 23.87197 d | 33.72 | 2.45 | 8.655 | 61 | alias (inconsistent depths: χ²/dof 3.1; odd/even depths differ by 10.8σ; odd/even depths differ by 10.4σ (82 and -0 ppm): an eclipsing binary at 47.7439 d?) |
| 9.548882 d | 17 | 2.94 | 7.623 | 150 | alias (inconsistent depths: χ²/dof 1.9) |
| 15.91454 d | 21.44 | 2.95 | 7.347 | 89 | alias (inconsistent depths: χ²/dof 2.4) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

