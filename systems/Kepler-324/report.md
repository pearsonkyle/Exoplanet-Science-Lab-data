# Kepler-324

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243271716 | 10 | 2 min | 165,967 | 2459391 to 2460559 |
| Kepler | kplr011601584 | 15 | 29 min, 59 s | 164,505 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 10.85 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 4.853 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## KOI-1831 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 10.3) | — | 0.01157 +0.00071 −0.00072 | 89.68 +0.22 −0.22 | 0.279 +0.193 −0.188 | 50.68 +1.72 −1.56 | 4.966 +0.257 −0.354 | 134 +17 −16 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455700.16747 ± 0.00476, P 34.2092994 ± 0.000389 d, 165 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.936 +0.084 −0.095 g/cm³, every a/R★ from it): Rp/R★ 0.01145 +0.00080 −0.00069, i 89.64 +0.23 −0.22°, b 0.307 +0.186 −0.200, a/R★ 49.29 +0.70 −0.82.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 11960 m/s, mass < 203.7 M Jup (95%), e held.

![KOI-1831 d folded, Kepler](figures/KOI-1831_d_kepler_fold.svg)

## Kepler-324 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 21.9) | — | 0.01241 +0.00037 −0.00033 | 89.06 +0.62 −0.58 | 0.213 +0.123 −0.139 | 12.88 +0.36 −0.36 | 2.557 +0.068 −0.059 | 154 +9 −8 | ok, 233 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 252 transits folded at one period: T0 2455691.42360 ± 0.00227, P 4.3853839 ± 0.0000238 d, 154 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.936 +0.084 −0.095 g/cm³, every a/R★ from it): Rp/R★ 0.01190 +0.00061 −0.00057, i 88.90 +0.68 −0.67°, b 0.239 +0.143 −0.149, a/R★ 12.53 +0.18 −0.21.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 8650 m/s, mass < 68.37 M Jup (95%), e held.

![Kepler-324 b folded, Kepler](figures/Kepler-324_b_kepler_fold.svg)

## Kepler-324 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.43) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 8.67 | 0.02953 +0.00047 −0.00048 | 89.90 +0.07 −0.09 | 0.117 +0.100 −0.077 | 64.76 +1.10 −1.21 | 6.228 +0.091 −0.091 | 872 +28 −28 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.43; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.3 yr; T0 2455637.690651 ± 0.005340, P 51.81061387 ± 7.5e-4 d; χ²ᵣ 16.14, scatter 32.72 min (median error 8.67 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1712.6 d, half-amplitude 53.59 ± 17.1 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.16e-7 (near the sampling: an alias is possible).

![O − C of Kepler-324 c](figures/Kepler-324_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.936 +0.084 −0.095 g/cm³, every a/R★ from it): Rp/R★ 0.02958 +0.00042 −0.00041, i 89.90 +0.07 −0.08°, b 0.111 +0.089 −0.076, a/R★ 65.01 +0.93 −1.08.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 6210 m/s, mass < 112.8 M Jup (95%), e held.

![Kepler-324 c folded, Kepler](figures/Kepler-324_c_kepler_fold.svg)

## Kepler-324 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.55) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 16.3) | — | 0.02255 +0.00184 −0.00158 | 88.04 +0.08 −0.07 | 0.959 +0.006 −0.008 | 28.08 +1.05 −0.98 | 1.356 +0.066 −0.066 | 508 +86 −69 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455688.28951 ± 0.00107, P 13.9794454 ± 0.0000357 d, 294 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.936 +0.084 −0.095 g/cm³, every a/R★ from it): Rp/R★ 0.02292 +0.00147 −0.00133, i 87.97 +0.03 −0.04°, b 0.961 +0.005 −0.006, a/R★ 27.14 +0.39 −0.45.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 12850 m/s, mass < 158.2 M Jup (95%), e held.

![Kepler-324 e folded, Kepler](figures/Kepler-324_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-324 b, Kepler-324 c, Kepler-324 e, KOI-1831 d subtracted; 165,119 points over 1168.55 d, white noise 11320 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.09. Listed: 92.04286 d (12290 ppm, SNR 12.57, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.04286 d | 12290 | 3.13 | 12.57 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -5.0σ; another planet's transit or a gap's edge?)) |
| 78.66655 d | 12010 | 3.13 | 12.44 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 4, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (18822 and 5020 ppm): an eclipsing binary at 157.3331 d?) |
| 90.87445 d | 10990 | 3.71 | 12.2 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, -5.1σ; another planet's transit or a gap's edge?)) |
| 95.75225 d | 10050 | 3.4 | 11.25 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 9.1σ (18061 and 2818 ppm): an eclipsing binary at 191.5045 d?) |
| 73.28799 d | 7349 | 3.13 | 11.01 | 4 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 14, 8.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-324 b, Kepler-324 c, Kepler-324 e, KOI-1831 d subtracted; 163,802 points over 1450.04 d, white noise 219.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.17984 d | 95.92 | 5.2 | 6.416 | 26 | residue (one transit deviates (epoch 35, 3.5σ; another planet's transit or a gap's edge?)) |
| 5.256856 d | 78.94 | 0.881 | 6.028 | 15 | residue |
| 3.221381 d | 72.34 | 0.583 | 5.658 | 25 | alias |
| 1.845401 d | 47.18 | 0.763 | 5.568 | 45 | alias |
| 0.8470321 d | 45.99 | 0.347 | 5.479 | 96 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-324 b, Kepler-324 c, Kepler-324 e, KOI-1831 d subtracted; 328,932 points over 5594.69 d, white noise 234.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.99677 d | 163.2 | 2.7 | 5.694 | 16 | alias |
| 40.37194 d | 93.72 | 3.8 | 5.225 | 30 | alias |
| 67.92338 d | 143 | 2.97 | 5.096 | 17 | alias |
| 33.19542 d | 99.05 | 2.54 | 5.065 | 37 | alias |
| 44.90799 d | 113 | 2.81 | 4.943 | 25 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

