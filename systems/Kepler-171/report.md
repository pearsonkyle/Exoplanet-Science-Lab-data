# Kepler-171

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239229224 | 4 | 2 min | 74,179 | 2460313 to 2460559 |
| Kepler | kplr006381846 | 22 | 29 min, 59 s | 456,854 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 28.52 ppt. ZTF g: 21.83 d in 1 of 9 seasons (not reliable), rms beyond its errors 4.379 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 1.585 mmag (an upper bound).

## Kepler-171 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 308 | folded (SNR 65.3) | — | 0.02572 +0.00045 −0.00045 | 89.02 +0.66 −0.71 | 0.194 +0.134 −0.129 | 11.46 +0.24 −0.38 | 2.794 +0.033 −0.033 | 662 +23 −23 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 331 transits folded at one period: T0 2455694.43023 ± 0.00244, P 4.1669731 ± 0.0000241 d, 666 ppm in the fold.

Kepler fit: 152 of 304 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.616 +0.151 −0.143 g/cm³, every a/R★ from it): Rp/R★ 0.02625 +0.00074 −0.00064, i 89.02 +0.65 −0.74°, b 0.194 +0.139 −0.128, a/R★ 11.40 +0.34 −0.35.

**Velocities:** no velocities.

![Kepler-171 b folded, Kepler](figures/Kepler-171_b_kepler_fold.svg)

## Kepler-171 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 112 | folded (SNR 46.9) | — | 0.03141 +0.00050 −0.00055 | 88.08 +0.17 −0.15 | 0.756 +0.025 −0.034 | 22.52 +1.17 −0.93 | 2.725 +0.046 −0.041 | 986 +32 −34 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455692.58373 ± 0.00228, P 11.4634602 ± 0.000062 d, 829 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.616 +0.151 −0.143 g/cm³, every a/R★ from it): Rp/R★ 0.03160 +0.00054 −0.00059, i 88.06 +0.10 −0.11°, b 0.759 +0.019 −0.020, a/R★ 22.39 +0.68 −0.68.

**Velocities:** no velocities.

![Kepler-171 c folded, Kepler](figures/Kepler-171_c_kepler_fold.svg)

## Kepler-171 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 10.2) | — | 0.01608 +0.00128 −0.00146 | 89.29 +0.30 −0.12 | 0.645 +0.088 −0.268 | 51.75 +2.49 −2.18 | 4.552 +0.905 −0.386 | 259 +43 −45 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455713.95360 ± 0.00464, P 39.6065703 ± 0.000436 d, 247 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.616 +0.151 −0.143 g/cm³, every a/R★ from it): Rp/R★ 0.01515 +0.00102 −0.00101, i 89.64 +0.22 −0.19°, b 0.319 +0.172 −0.197, a/R★ 51.17 +1.54 −1.56.

**Velocities:** no velocities.

![Kepler-171 d folded, Kepler](figures/Kepler-171_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-171 b, Kepler-171 c, Kepler-171 d subtracted; 73,854 points over 246.344 d, white noise 29990 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.401303 d | 9639 | 0.212 | 5.94 | 73 | alias |
| 3.860462 d | 4633 | 2.62 | 5.855 | 25 | unstable |
| 0.6913981 d | 6525 | 0.159 | 4.913 | 147 | alias |
| 3.011552 d | 3413 | 2.43 | 4.863 | 35 | candidate |
| 1.790606 d | 5061 | 0.604 | 4.739 | 60 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-171 b, Kepler-171 c, Kepler-171 d subtracted; 455,774 points over 1459.41 d, white noise 344.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.61868 d | 226.7 | 4.83 | 9.644 | 30 | residue (inconsistent depths: χ²/dof 6.3) |
| 79.23608 d | 322.2 | 4.05 | 9.15 | 17 | residue (inconsistent depths: χ²/dof 4.1) |
| 19.80985 d | 135.5 | 3.53 | 6.764 | 61 | residue (inconsistent depths: χ²/dof 3.8; odd/even depths differ by 5.7σ; odd/even depths differ by 5.8σ (256 and 21 ppm): an eclipsing binary at 39.6197 d?) |
| 63.85178 d | 356.5 | 1.53 | 6.736 | 20 | candidate |
| 2.974942 d | 142.7 | 0.389 | 6.353 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-171 b, Kepler-171 c, Kepler-171 d subtracted; 529,789 points over 5594.65 d, white noise 345.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.61895 d | 239 | 4.45 | 9.763 | 33 | residue (inconsistent depths: χ²/dof 5.6; odd/even depths differ by 3.0σ) |
| 79.23575 d | 325.5 | 4.05 | 9.415 | 19 | residue (inconsistent depths: χ²/dof 4.0) |
| 19.81021 d | 132 | 3.88 | 7.037 | 66 | residue (inconsistent depths: χ²/dof 4.0; odd/even depths differ by 6.2σ; odd/even depths differ by 6.1σ (249 and 20 ppm): an eclipsing binary at 39.6204 d?) |
| 63.85169 d | 348.9 | 1.67 | 6.842 | 22 | alias |
| 23.77444 d | 131.7 | 3.45 | 6.215 | 58 | alias (inconsistent depths: χ²/dof 2.5) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

