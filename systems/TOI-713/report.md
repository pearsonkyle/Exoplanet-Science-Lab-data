# TOI-713

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 167600516 | 44 | 2 min | 704,496 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 44 sectors; 5-95 % range 1.319 ppt. ZTF: none (south of its sky, or too bright).

## TOI-713 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 524 | folded (SNR 18.4) | — | 0.01597 +0.00068 −0.00073 | 85.05 +0.50 −0.50 | 0.765 +0.036 −0.045 | 8.84 +0.46 −0.47 | 1.088 +0.046 −0.042 | 255 +22 −23 | ok, 262 windows |

TESS: too shallow to time transit by transit; all 650 transits folded at one period: T0 2459686.49171 ± 0.000903, P 1.8715227 ± 0.00000215 d, 232 ppm in the fold.

TESS fit: 262 of 523 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.853 +0.500 −0.555 g/cm³, every a/R★ from it): Rp/R★ 0.01605 +0.00188 −0.00168, i 85.20 +0.92 −0.75°, b 0.750 +0.093 −0.145, a/R★ 8.94 +0.37 −0.45.

**Transits and velocities in one fit** (60 velocities: ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 60; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 1.331 m/s, mass < 0.005986 M Jup (95%), e 0.210 +0.276 −0.151 (consistent with zero: under 0.675 at 95%). The catalogue: K 1.062 m/s, 0.0055187 M Jup, e 0. Also fitted as velocity signals: TOI-713 c (K 0.9 m/s).

![TOI-713 b folded, TESS](figures/TOI-713_b_tess_fold.svg)

## TOI-713 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 22 | 8.72 | 0.03185 +0.00071 −0.00069 | 89.68 +0.15 −0.13 | 0.355 +0.114 −0.161 | 64.23 +3.02 −3.46 | 4.148 +0.059 −0.055 | 1014 +46 −44 | ok, 22 windows |

**All missions on one line:** 22 times over 7.3 yr; T0 2459714.685273 ± 0.001220, P 35.99923944 ± 5.1e-5 d; χ²ᵣ 0.6179, scatter 8.865 min (median error 8.72 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4139 ± 4700 ms/yr (ΔBIC 2.316).

![O − C of TOI-713 c](figures/TOI-713_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.853 +0.500 −0.555 g/cm³, every a/R★ from it): Rp/R★ 0.03217 +0.00089 −0.00089, i 89.72 +0.17 −0.13°, b 0.310 +0.129 −0.189, a/R★ 64.15 +2.67 −3.24.

**Transits and velocities in one fit** (63 velocities: ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 63; left out as too coarse for this planet: Gaia RVS): K 1.17 +0.29 −0.33 m/s, mass 0.0133 +0.0036 −0.0037 M Jup (4.2 M⊕), e 0.351 +0.103 −0.104, ω 344.1 +21.2 −28.1°. The catalogue: K 1.548 m/s, 0.02051736 M Jup, e 0.26. Also fitted as velocity signals: TOI-713 b (K 0.6 m/s).

![TOI-713 c folded, TESS](figures/TOI-713_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-713 b, TOI-713 c subtracted; 701,435 points over 2720.54 d, white noise 1411 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.54411 d | 218.1 | 2.38 | 5.425 | 22 | candidate |
| 65.33637 d | 402.8 | 0.995 | 5.313 | 15 | candidate |
| 31.05991 d | 202 | 1.96 | 5.212 | 30 | candidate |
| 15.05254 d | 173.7 | 0.93 | 4.568 | 64 | candidate |
| 75.26783 d | 290.8 | 1.55 | 4.492 | 13 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

