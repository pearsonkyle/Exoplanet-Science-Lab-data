# Kepler-1996

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164892125 | 5 | 2 min | 80,684 | 2460313 to 2460559 |
| Kepler | kplr009758089 | 17 | 29 min, 59 s | 166,991 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 15.54 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 12.38 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1996 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | folded (SNR 26.2) | — | 0.02369 +0.00065 −0.00073 | 89.40 +0.08 −0.08 | 0.561 +0.053 −0.065 | 53.63 +1.98 −1.99 | 3.947 +0.114 −0.100 | 561 +31 −34 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455695.69189 ± 0.00341, P 32.3759779 ± 0.000262 d, 535 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.901 +0.310 −0.311 g/cm³, every a/R★ from it): Rp/R★ 0.02356 +0.00070 −0.00066, i 89.43 +0.08 −0.08°, b 0.540 +0.058 −0.063, a/R★ 54.37 +1.88 −2.02.

**Velocities:** no velocities.

![Kepler-1996 b folded, Kepler](figures/Kepler-1996_b_kepler_fold.svg)

## Kepler-1996 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 9.79 | 0.03158 +0.00083 −0.00080 | 89.82 +0.09 −0.06 | 0.332 +0.097 −0.165 | 109.17 +3.88 −4.15 | 6.337 +0.125 −0.120 | 997 +53 −50 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 3.8 yr; T0 2455752.278654 ± 0.002330, P 92.72961789 ± 4.6e-4 d; χ²ᵣ 1.593, scatter 11.33 min (median error 9.79 min). No flag.

No period stands out in the O − C.

Period change (not significant): 60240 ± 75100 ms/yr (ΔBIC 1.461).

![O − C of Kepler-1996 c](figures/Kepler-1996_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.901 +0.310 −0.311 g/cm³, every a/R★ from it): Rp/R★ 0.03156 +0.00076 −0.00082, i 89.83 +0.08 −0.06°, b 0.317 +0.103 −0.156, a/R★ 109.66 +3.78 −4.07.

**Velocities:** no velocities.

![Kepler-1996 c folded, Kepler](figures/Kepler-1996_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1996 b, Kepler-1996 c subtracted; 80,230 points over 246.343 d, white noise 17090 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.547176 d | 6201 | 0.749 | 5.734 | 14 | candidate |
| 8.007415 d | 4119 | 1.73 | 5.599 | 13 | candidate |
| 1.586663 d | 2611 | 0.799 | 5.503 | 67 | candidate |
| 0.8115883 d | 1695 | 0.915 | 5.455 | 137 | candidate |
| 0.6223284 d | 2145 | 0.388 | 5.137 | 179 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1996 b, Kepler-1996 c subtracted; 166,335 points over 1459.45 d, white noise 298.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.43423 d | 198.4 | 0.933 | 6.541 | 5 | candidate |
| 17.32823 d | 101.9 | 3.01 | 5.931 | 66 | alias |
| 22.64801 d | 175.2 | 1.38 | 5.893 | 40 | alias |
| 9.091152 d | 69.57 | 3.14 | 5.753 | 125 | alias |
| 20.72542 d | 90.76 | 3.71 | 5.652 | 59 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1996 b, Kepler-1996 c subtracted; 246,615 points over 5594.69 d, white noise 301.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.64802 d | 175.7 | 1.38 | 6.032 | 43 | alias |
| 51.56591 d | 229.6 | 1.48 | 5.702 | 26 | alias |
| 65.87323 d | 238.4 | 1.98 | 5.693 | 19 | alias |
| 28.66337 d | 195.7 | 1.22 | 5.647 | 23 | candidate |
| 39.79873 d | 162.9 | 2.51 | 5.593 | 31 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

