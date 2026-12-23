# Kepler-228

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010872983 | 20 | 29 min, 59 s | 525,951 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-228 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 377 | folded (SNR 13.2) | — | 0.01448 +0.00083 −0.00083 | 87.29 +1.77 −1.62 | 0.340 +0.197 −0.221 | 7.24 +0.39 −0.35 | 2.564 +0.170 −0.206 | 210 +25 −23 | ok, 189 windows |

Kepler: too shallow to time transit by transit; all 403 transits folded at one period: T0 2455713.23309 ± 0.00177, P 2.5665991 ± 0.0000111 d, 206 ppm in the fold.

Kepler fit: 189 of 377 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.090 +0.081 −0.117 g/cm³, every a/R★ from it): Rp/R★ 0.01182 +0.00394 −0.00327, i 84.34 +3.50 −2.82°, b 0.706 +0.350 −0.431, a/R★ 7.24 +0.17 −0.27.

**Velocities:** no velocities.

![Kepler-228 b folded, Kepler](figures/Kepler-228_b_kepler_fold.svg)

## Kepler-228 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 232 | folded (SNR 35.1) | — | 0.02354 +0.00066 −0.00061 | 88.65 +0.89 −0.90 | 0.235 +0.139 −0.154 | 9.89 +0.32 −0.39 | 3.172 +0.068 −0.070 | 554 +31 −28 | ok, 115 windows |

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455712.96699 ± 0.00264, P 4.1344290 ± 0.0000266 d, 571 ppm in the fold.

Kepler fit: 115 of 230 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.090 +0.081 −0.117 g/cm³, every a/R★ from it): Rp/R★ 0.02557 +0.00148 −0.00138, i 87.57 +0.98 −0.85°, b 0.417 +0.140 −0.164, a/R★ 9.95 +0.24 −0.37.

**Velocities:** no velocities.

![Kepler-228 c folded, Kepler](figures/Kepler-228_c_kepler_fold.svg)

## Kepler-228 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 86 | 73 | 12.3 | 0.03645 +0.00051 −0.00050 | 89.39 +0.41 −0.45 | 0.205 +0.137 −0.135 | 19.02 +0.39 −0.76 | 4.525 +0.043 −0.039 | 1329 +37 −36 | ok, 73 windows |

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 73 times over 3.8 yr; T0 2455658.765384 ± 0.000858, P 11.09431111 ± 2.7e-5 d; χ²ᵣ 0.9195, scatter 13.48 min (median error 12.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5296 ± 4250 ms/yr (ΔBIC 2.735).

![O − C of Kepler-228 d](figures/Kepler-228_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.090 +0.081 −0.117 g/cm³, every a/R★ from it): Rp/R★ 0.03580 +0.00076 −0.00078, i 89.42 +0.40 −0.46°, b 0.196 +0.143 −0.134, a/R★ 19.21 +0.46 −0.72.

**Velocities:** no velocities.

![Kepler-228 d folded, Kepler](figures/Kepler-228_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-228 b, Kepler-228 c, Kepler-228 d subtracted; 524,684 points over 1421.2 d, white noise 577.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.07988 d | 425 | 2.19 | 4.655 | 10 | candidate |
| 26.15228 d | 279.2 | 1.26 | 4.596 | 28 | candidate |
| 21.94432 d | 315.1 | 0.831 | 4.497 | 16 | alias |
| 33.1887 d | 245.6 | 2.07 | 4.471 | 29 | alias |
| 53.39364 d | 270.5 | 2.04 | 3.909 | 19 |  |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

