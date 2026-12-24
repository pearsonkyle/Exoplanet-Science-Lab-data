# Kepler-198

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122519154 | 7 | 30 min, 10 min, 2 min | 51,718 | 2458683 to 2460367 |
| Kepler | kplr003541946 | 17 | 29 min, 59 s | 185,403 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 12.5 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-198 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.68) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 62 | 8.35 | 0.02728 +0.00037 −0.00035 | 89.72 +0.18 −0.23 | 0.154 +0.118 −0.101 | 31.19 +0.53 −0.75 | 4.414 +0.054 −0.057 | 744 +20 −19 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.68; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 62 times over 3.9 yr; T0 2455762.617114 ± 0.001480, P 17.79003865 ± 6.3e-5 d; χ²ᵣ 5.357, scatter 28.59 min (median error 8.35 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 2495 ± 10600 ms/yr (ΔBIC 3.829).

![O − C of Kepler-198 b](figures/Kepler-198_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.818 +0.089 −0.106 g/cm³, every a/R★ from it): Rp/R★ 0.02723 +0.00035 −0.00035, i 89.75 +0.17 −0.21°, b 0.138 +0.114 −0.089, a/R★ 31.22 +0.50 −0.62.

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 7361 m/s, mass < 100.7 M Jup (95%), e held.

![Kepler-198 b folded, Kepler](figures/Kepler-198_b_kepler_fold.svg)

## Kepler-198 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.12) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 18 | 7.22 | 0.02756 +0.00061 −0.00054 | 89.27 +0.05 −0.04 | 0.797 +0.019 −0.023 | 62.64 +2.34 −2.25 | 3.923 +0.087 −0.083 | 760 +34 −29 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.7 yr; T0 2455795.620479 ± 0.002980, P 49.56744257 ± 3.6e-4 d; χ²ᵣ 6.737, scatter 41.18 min (median error 7.22 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 16550 ± 67200 ms/yr (ΔBIC 2.481).

![O − C of Kepler-198 c](figures/Kepler-198_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.818 +0.089 −0.106 g/cm³, every a/R★ from it): Rp/R★ 0.02770 +0.00051 −0.00049, i 89.26 +0.02 −0.03°, b 0.802 +0.012 −0.011, a/R★ 61.81 +0.99 −1.22.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 7489 m/s, mass < 148.1 M Jup (95%), e held.

![Kepler-198 c folded, Kepler](figures/Kepler-198_c_kepler_fold.svg)

## Kepler-198 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 139 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 848 | folded (SNR 48.3) | — | 0.01414 +0.00029 −0.00029 | 87.79 +1.48 −1.40 | 0.216 +0.129 −0.144 | 5.56 +0.15 −0.16 | 1.784 +0.040 −0.034 | 200 +8 −8 | ok, 880 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 949 transits folded at one period: T0 2455694.18419 ± 0.00154, P 1.3118440 ± 0.00000479 d, 205 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.818 +0.089 −0.106 g/cm³, every a/R★ from it): Rp/R★ 0.01391 +0.00047 −0.00048, i 87.16 +1.65 −1.45°, b 0.273 +0.136 −0.158, a/R★ 5.49 +0.09 −0.11.

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 6746 m/s, mass < 37.41 M Jup (95%), e held.

![Kepler-198 d folded, Kepler](figures/Kepler-198_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-198 b, Kepler-198 c, Kepler-198 d subtracted; 51,472 points over 1684.07 d, white noise 6583 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.87945 d | 122500 | 1.77 | 27.57 | 1 | alias (1 transit with data) |
| 45.43972 d | 122500 | 1.77 | 27.57 | 1 | unstable (1 transit with data) |
| 99.14061 d | 115700 | 2.15 | 27.53 | 1 | residue (1 transit with data; odd/even depths differ by 16.4σ (29810 and 116091 ppm): an eclipsing binary at 198.2812 d?) |
| 83.88765 d | 117600 | 2.15 | 27.5 | 1 | alias (1 transit with data; odd/even depths differ by 16.4σ (29778 and 116096 ppm): an eclipsing binary at 167.7753 d?; odd/even transits offset by 79.8 min (10.4σ): an eccentric eclipsing binary at 167.7753 d?) |
| 60.58596 d | 116600 | 2.09 | 27.5 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-198 b, Kepler-198 c, Kepler-198 d subtracted; 184,720 points over 1459.45 d, white noise 164.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.120428 d | 32.51 | 10.5 | 14.32 | 1051 | threshold (inconsistent depths: χ²/dof 2.0) |
| 2.240799 d | 36.38 | 9.45 | 10.8 | 528 | threshold (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.498, 89% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 0.6042826 d | 25.14 | 5 | 10.8 | 1929 | threshold (inconsistent depths: χ²/dof 1.7) |
| 0.7171484 d | 23 | 7.4 | 10.71 | 1633 | threshold (inconsistent depths: χ²/dof 2.1) |
| 53.78109 d | 153.9 | 11.7 | 10.46 | 23 | unstable (inconsistent depths: χ²/dof 6.9; odd/even depths differ by 3.2σ; odd/even transits offset by 234.6 min (3.1σ): an eccentric eclipsing binary at 107.5622 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-198 b, Kepler-198 c, Kepler-198 d subtracted; 236,227 points over 5402.93 d, white noise 169.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.56602 d | 67.34 | 7.1 | 7.204 | 90 | alias (one transit deviates (epoch 256, -14.3σ; another planet's transit or a gap's edge?)) |
| 13.33384 d | 54.1 | 6.9 | 5.871 | 99 | residue (inconsistent depths: χ²/dof 2.3) |
| 14.37463 d | 57.06 | 6.01 | 5.868 | 95 | alias (inconsistent depths: χ²/dof 2.0) |
| 16.31497 d | 49.41 | 7.37 | 5.12 | 83 | alias (one transit deviates (epoch 26, 7.7σ; another planet's transit or a gap's edge?)) |
| 14.1673 d | 73.08 | 1.38 | 4.17 | 75 | alias (one transit deviates (epoch 54, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

