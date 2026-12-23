# Kepler-331

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004263293 | 25 | 29 min, 59 s | 641,616 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: 8.665 d in 3 of 8 seasons, rms beyond its errors 19.55 mmag (an upper bound). ZTF r: 8.67 d in 3 of 9 seasons, rms beyond its errors 12.51 mmag (an upper bound). Rotation period: **8.665 d** (ZTF g).

## Kepler-331 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 148 | folded (SNR 34.2) | — | 0.03291 +0.00069 −0.00080 | 88.88 +0.23 −0.19 | 0.477 +0.065 −0.082 | 24.48 +1.04 −0.94 | 2.417 +0.041 −0.039 | 1083 +46 −52 | ok, 148 windows |

Kepler: too shallow to time transit by transit; all 157 transits folded at one period: T0 2455677.29921 ± 0.002, P 8.4574735 ± 0.0000411 d, 1030 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 50 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.871 +0.473 −0.410 g/cm³, every a/R★ from it): Rp/R★ 0.03078 +0.00113 −0.00108, i 88.86 +0.25 −0.20°, b 0.489 +0.068 −0.098, a/R★ 24.46 +0.96 −0.90.

**Velocities:** no velocities.

![Kepler-331 b folded, Kepler](figures/Kepler-331_b_kepler_fold.svg)

## Kepler-331 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 74 | folded (SNR 25.6) | — | 0.03538 +0.00083 −0.00089 | 89.08 +0.10 −0.10 | 0.629 +0.043 −0.052 | 39.12 +1.49 −1.48 | 2.772 +0.079 −0.061 | 1252 +60 −62 | ok, 74 windows |

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455677.53305 ± 0.00235, P 17.2811040 ± 0.0000985 d, 1010 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.871 +0.473 −0.410 g/cm³, every a/R★ from it): Rp/R★ 0.03426 +0.00116 −0.00130, i 89.06 +0.11 −0.09°, b 0.648 +0.045 −0.058, a/R★ 39.39 +1.54 −1.44.

**Velocities:** no velocities.

![Kepler-331 c folded, Kepler](figures/Kepler-331_c_kepler_fold.svg)

## Kepler-331 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 40 | folded (SNR 15.7) | — | 0.03364 +0.00137 −0.00133 | 89.21 +0.06 −0.05 | 0.810 +0.024 −0.031 | 59.02 +2.41 −2.04 | 2.669 +0.115 −0.116 | 1132 +94 −88 | ok, 40 windows |

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455682.22167 ± 0.0022, P 32.1339201 ± 0.000172 d, 866 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.871 +0.473 −0.410 g/cm³, every a/R★ from it): Rp/R★ 0.03363 +0.00135 −0.00132, i 89.23 +0.05 −0.05°, b 0.805 +0.025 −0.030, a/R★ 59.56 +2.33 −2.18.

**Velocities:** no velocities.

![Kepler-331 d folded, Kepler](figures/Kepler-331_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-331 b, Kepler-331 c, Kepler-331 d subtracted; 640,013 points over 1426.42 d, white noise 844 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.28111 d | 421.3 | 4.83 | 14.86 | 73 | residue (inconsistent depths: χ²/dof 7.0) |
| 34.56233 d | 553.3 | 3.35 | 11.34 | 37 | residue (inconsistent depths: χ²/dof 5.6; secondary eclipse at phase 0.499, 69% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 51.85409 d | 523.9 | 4.53 | 10.05 | 24 | residue (inconsistent depths: χ²/dof 7.7; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (686 and 356 ppm): an eclipsing binary at 103.7082 d?) |
| 5.760405 d | 162.3 | 4.68 | 9.489 | 212 | residue (inconsistent depths: χ²/dof 4.1) |
| 86.42114 d | 509.9 | 6.6 | 9.361 | 14 | alias (inconsistent depths: χ²/dof 8.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

