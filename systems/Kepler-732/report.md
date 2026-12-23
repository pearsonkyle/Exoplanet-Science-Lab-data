# Kepler-732

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164555597 | 9 | 2 min | 153,307 | 2459391 to 2460559 |
| Kepler | kplr009388479 | 22 | 29 min, 59 s | 456,852 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 12.72 ppt. ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-732 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 5.82) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | 137 | 4.44 | 0.04351 +0.00054 −0.00055 | 89.30 +0.27 −0.23 | 0.353 +0.095 −0.132 | 28.98 +1.18 −1.24 | 2.452 +0.022 −0.018 | 1893 +47 −47 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.82; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 31 windows (the model integrates over the longer exposure).

**All missions on one line:** 137 times over 4.0 yr; T0 2455721.502137 ± 0.000274, P 9.46782482 ± 6.8e-6 d; χ²ᵣ 1.296, scatter 5.943 min (median error 4.44 min). No flag.

No period stands out in the O − C.

Period change (not significant): -422.3 ± 1050 ms/yr (ΔBIC 4.71).

![O − C of Kepler-732 b](figures/Kepler-732_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 5.185 +0.691 −0.620 g/cm³, every a/R★ from it): Rp/R★ 0.04321 +0.00066 −0.00061, i 89.33 +0.31 −0.22°, b 0.339 +0.094 −0.151, a/R★ 29.07 +1.24 −1.21.

**Velocities:** no useful velocities.

![Kepler-732 b folded, Kepler](figures/Kepler-732_b_kepler_fold.svg)

## Kepler-732 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 239 | part by part | — | 0.04350 +0.00195 −0.00225 | 85.69 +1.35 −0.99 | 0.443 +0.081 −0.127 | 5.90 +0.28 −0.26 | 1.091 +0.023 −0.023 | 1892 +173 −191 | ok, 240 windows |
| Kepler | 1416 | folded (SNR 80.7) | — | 0.02534 +0.00046 −0.00048 | 86.32 +1.75 −1.15 | 0.379 +0.097 −0.172 | 5.92 +0.28 −0.27 | 1.105 +0.016 −0.013 | 642 +24 −24 | ok, 694 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459433.03888 ± null, P 0.8846912 ± 0.00000187 d, 667 ppm in the fold.

Kepler: too shallow to time transit by transit; all 1527 transits folded at one period: T0 2455694.47544 ± 0.000982, P 0.8930398 ± 0.00000208 d, 629 ppm in the fold.

Kepler fit: 694 of 1387 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 5.185 +0.691 −0.620 g/cm³, every a/R★ from it): Rp/R★ 0.02485 +0.00073 −0.00065, i 87.44 +1.71 −1.65°, b 0.271 +0.158 −0.180, a/R★ 6.02 +0.26 −0.25.

**Velocities:** no useful velocities.

![Kepler-732 c folded, TESS](figures/Kepler-732_c_tess_fold.svg)

![Kepler-732 c folded, Kepler](figures/Kepler-732_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-732 b, Kepler-732 c subtracted; 152,474 points over 1168.25 d, white noise 13180 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.19552 d | 9732 | 0.895 | 6.62 | 4 | alias (single event: one transit carries 54% of the SNR²) |
| 42.09762 d | 6948 | 1.07 | 6.366 | 6 | alias |
| 22.88367 d | 5767 | 0.89 | 5.489 | 8 | candidate |
| 10.06029 d | 2544 | 1.47 | 5.205 | 22 | unstable |
| 0.8194378 d | 1480 | 0.361 | 5.15 | 255 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-732 b, Kepler-732 c subtracted; 455,798 points over 1459.45 d, white noise 361.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8930355 d | 74.33 | 0.953 | 8.909 | 315 | residue (inconsistent depths: χ²/dof 3.9) |
| 50.0084 d | 263.1 | 3.32 | 8.036 | 26 | threshold (inconsistent depths: χ²/dof 3.8) |
| 1.786061 d | 97.45 | 0.857 | 7.854 | 160 | residue (inconsistent depths: χ²/dof 3.8) |
| 25.00722 d | 226.1 | 2.24 | 7.792 | 51 | alias (inconsistent depths: χ²/dof 2.9) |
| 26.79072 d | 151.3 | 4.59 | 7.453 | 47 | alias (inconsistent depths: χ²/dof 2.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-732 b, Kepler-732 c subtracted; 604,259 points over 5594.69 d, white noise 377.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8930383 d | 83.17 | 0.731 | 9.174 | 552 | residue (inconsistent depths: χ²/dof 2.6) |
| 77.8787 d | 227.5 | 6.03 | 8.523 | 19 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 8, 11.7σ; another planet's transit or a gap's edge?)) |
| 1.786061 d | 103 | 0.79 | 8.363 | 278 | alias (inconsistent depths: χ²/dof 2.8) |
| 87.24205 d | 458 | 1.94 | 8.082 | 17 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 7, 9.1σ; another planet's transit or a gap's edge?); odd/even transits offset by 32.9 min (3.8σ): an eccentric eclipsing binary at 174.4841 d?) |
| 46.65436 d | 189.9 | 4.89 | 7.915 | 34 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 14, 10.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

