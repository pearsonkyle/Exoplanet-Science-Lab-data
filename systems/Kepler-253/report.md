# Kepler-253

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63065911 | 1 | 2 min | 17,230 | 2460507 to 2460533 |
| Kepler | kplr008689373 | 25 | 29 min, 59 s | 638,163 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 37.07 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-253 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.89) | — | — | — | — | — | — | — | not run |
| Kepler | 306 | folded (SNR 21.8) | — | 0.01872 +0.00080 −0.00082 | 87.35 +0.53 −0.42 | 0.569 +0.071 −0.099 | 12.28 +0.61 −0.53 | 1.996 +0.080 −0.097 | 350 +31 −30 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 337 transits folded at one period: T0 2455692.81358 ± 0.00175, P 3.7840319 ± 0.0000157 d, 334 ppm in the fold.

Kepler fit: 152 of 304 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.265 +0.169 −0.195 g/cm³, every a/R★ from it): Rp/R★ 0.01816 +0.00137 −0.00147, i 88.29 +1.11 −0.99°, b 0.360 +0.200 −0.234, a/R★ 11.97 +0.29 −0.35.

**Velocities:** no velocities.

![Kepler-253 b folded, Kepler](figures/Kepler-253_b_kepler_fold.svg)

## Kepler-253 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 45.4) | — | 0.02913 +0.00045 −0.00048 | 89.68 +0.21 −0.30 | 0.126 +0.116 −0.085 | 22.87 +0.38 −0.50 | 3.495 +0.044 −0.045 | 849 +27 −28 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455697.23089 ± 0.00297, P 10.2819501 ± 0.0000726 d, 888 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 38 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.265 +0.169 −0.195 g/cm³, every a/R★ from it): Rp/R★ 0.03043 +0.00076 −0.00073, i 89.62 +0.26 −0.31°, b 0.155 +0.120 −0.106, a/R★ 23.31 +0.57 −0.69.

**Velocities:** no velocities.

![Kepler-253 c folded, Kepler](figures/Kepler-253_c_kepler_fold.svg)

## Kepler-253 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.19) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | 50 | 10.2 | 0.03599 +0.00056 −0.00055 | 89.68 +0.22 −0.22 | 0.192 +0.120 −0.130 | 34.63 +0.73 −1.11 | 4.058 +0.047 −0.041 | 1295 +41 −39 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.19; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 20 windows (the model integrates over the longer exposure).

**All missions on one line:** 50 times over 3.9 yr; T0 2455686.052133 ± 0.001220, P 18.11986911 ± 5.8e-5 d; χ²ᵣ 1.76, scatter 14.02 min (median error 10.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 5622 ± 8900 ms/yr (ΔBIC 3.21).

![O − C of Kepler-253 d](figures/Kepler-253_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.265 +0.169 −0.195 g/cm³, every a/R★ from it): Rp/R★ 0.03575 +0.00074 −0.00067, i 89.63 +0.24 −0.20°, b 0.221 +0.111 −0.138, a/R★ 34.00 +0.83 −1.00.

**Velocities:** no velocities.

![Kepler-253 d folded, Kepler](figures/Kepler-253_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-253 b, Kepler-253 c, Kepler-253 d subtracted; 17,130 points over 26.5848 d, white noise 37520 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.263896 d | 13680 | 0.524 | 5.577 | 18 | alias |
| 4.396648 d | 25600 | 0.485 | 5.288 | 5 | candidate |
| 0.6323492 d | 8544 | 0.607 | 5.234 | 36 | alias |
| 11.84257 d | 23290 | 1.45 | 5.215 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 1.913033 d | 15970 | 0.497 | 5.164 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-253 b, Kepler-253 c, Kepler-253 d subtracted; 636,556 points over 1459.45 d, white noise 529.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.87582 d | 405.2 | 1.38 | 6.461 | 23 | alias (single event: one transit carries 53% of the SNR²) |
| 35.46897 d | 365.3 | 1.34 | 6.25 | 27 | candidate (single event: one transit carries 52% of the SNR²) |
| 8.529982 d | 163.7 | 1.42 | 6.064 | 127 | alias |
| 58.3994 d | 321.4 | 2.49 | 6.054 | 21 | alias |
| 2.605137 d | 129.1 | 0.662 | 5.819 | 157 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-253 b, Kepler-253 c, Kepler-253 d subtracted; 653,956 points over 5568.63 d, white noise 566.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.87585 d | 409.1 | 1.39 | 6.578 | 20 | candidate (single event: one transit carries 51% of the SNR²) |
| 88.47329 d | 454.6 | 2.42 | 6.549 | 13 | candidate (single event: one transit carries 62% of the SNR²) |
| 58.39975 d | 319.9 | 2.49 | 6.092 | 21 | alias |
| 8.52999 d | 166.3 | 1.38 | 6.082 | 126 | alias |
| 2.605134 d | 129.2 | 0.662 | 5.803 | 168 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

