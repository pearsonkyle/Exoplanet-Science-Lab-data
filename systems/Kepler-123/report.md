# Kepler-123

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272944990 | 4 | 2 min | 74,625 | 2460313 to 2460559 |
| Kepler | kplr007219825 | 19 | 29 min, 59 s | 332,757 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 11.82 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 2.704 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 6.459 mmag (an upper bound).

## Kepler-123 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 54 | 12.4 | 0.02210 +0.00032 −0.00035 | 88.37 +0.18 −0.16 | 0.641 +0.037 −0.044 | 22.49 +0.98 −0.84 | 4.659 +0.064 −0.057 | 489 +14 −15 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 54 times over 3.9 yr; T0 2455674.616921 ± 0.001330, P 17.23237397 ± 5.6e-5 d; χ²ᵣ 1.607, scatter 18.42 min (median error 12.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13830 ± 9220 ms/yr (ΔBIC 0.3676).

![O − C of Kepler-123 b](figures/Kepler-123_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.719 +0.102 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.02208 +0.00036 −0.00036, i 88.38 +0.19 −0.15°, b 0.632 +0.036 −0.048, a/R★ 22.43 +1.01 −0.83.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 38840 m/s, mass < 727.4 M Jup (95%), e held.

![Kepler-123 b folded, Kepler](figures/Kepler-123_b_kepler_fold.svg)

## Kepler-123 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 10.7) | — | 0.01129 +0.00058 −0.00058 | 88.60 +0.14 −0.12 | 0.734 +0.042 −0.049 | 29.97 +1.29 −1.21 | 4.739 +0.234 −0.243 | 128 +14 −13 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455697.76637 ± 0.00471, P 26.6954377 ± 0.000298 d, 107 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.719 +0.102 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.01000 +0.00087 −0.00105, i 88.59 +0.20 −0.14°, b 0.739 +0.060 −0.091, a/R★ 30.04 +1.36 −1.11.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 61360 m/s, mass < 1763 M Jup (95%), e held.

![Kepler-123 c folded, Kepler](figures/Kepler-123_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-123 b, Kepler-123 c subtracted; 74,310 points over 246.344 d, white noise 13310 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9221565 d | 2713 | 0.33 | 5.816 | 108 | candidate |
| 5.461464 d | 4203 | 0.701 | 5.648 | 20 | candidate |
| 1.407642 d | 2571 | 0.494 | 5.508 | 72 | candidate |
| 1.92661 d | 2128 | 0.903 | 5.268 | 53 | candidate |
| 13.67451 d | 4196 | 1.94 | 5.211 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-123 b, Kepler-123 c subtracted; 331,732 points over 1459.46 d, white noise 185.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.54715 d | 105.2 | 1.72 | 6.658 | 48 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 64, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (41 and 162 ppm): an eclipsing binary at 45.0943 d?) |
| 15.14723 d | 107.9 | 1.05 | 6.577 | 20 | unstable |
| 57.0405 d | 178.6 | 1.39 | 6.463 | 18 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 25, 16.0σ; another planet's transit or a gap's edge?)) |
| 2.210003 d | 41.46 | 0.794 | 5.842 | 88 | alias |
| 7.768618 d | 56.17 | 1.42 | 5.685 | 133 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-123 b, Kepler-123 c subtracted; 406,042 points over 5594.7 d, white noise 186.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.93632 d | 126.3 | 1.36 | 5.55 | 24 | candidate |
| 73.99244 d | 119.3 | 2.56 | 5.235 | 16 | alias |
| 81.57757 d | 106.3 | 2.86 | 4.884 | 17 | alias |
| 25.96854 d | 85.79 | 1.5 | 4.728 | 43 | alias |
| 65.5238 d | 171.9 | 0.939 | 4.676 | 4 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

