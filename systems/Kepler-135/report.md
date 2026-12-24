# Kepler-135

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122450088 | 7 | 30 min, 10 min, 3 min, 2 min | 45,812 | 2458683 to 2460367 |
| Kepler | kplr003642289 | 19 | 29 min, 59 s | 229,423 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 3.971 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.001 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 12.07 mmag (an upper bound).

## Kepler-135 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 201 | folded (SNR 59.6) | — | 0.01324 +0.00019 −0.00020 | 87.32 +0.49 −0.42 | 0.487 +0.056 −0.076 | 10.45 +0.40 −0.36 | 3.916 +0.050 −0.054 | 175 +5 −5 | ok, 209 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 228 transits folded at one period: T0 2455689.00297 ± 0.00343, P 6.0025272 ± 0.0000485 d, 168 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.594 +0.076 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.01323 +0.00029 −0.00030, i 87.07 +0.53 −0.41°, b 0.532 +0.057 −0.077, a/R★ 10.42 +0.43 −0.40.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 2760 m/s, mass < 26.51 M Jup (95%), e held.

![Kepler-135 b folded, Kepler](figures/Kepler-135_b_kepler_fold.svg)

## Kepler-135 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 17.1) | — | 0.00780 +0.00029 −0.00027 | 88.47 +0.51 −0.35 | 0.432 +0.082 −0.137 | 16.14 +0.64 −0.64 | 4.942 +0.173 −0.157 | 61 +5 −4 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455684.20330 ± 0.00427, P 11.4486445 ± 0.000115 d, 56.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.594 +0.076 −0.065 g/cm³, every a/R★ from it): Rp/R★ 0.00766 +0.00040 −0.00041, i 88.85 +0.75 −0.71°, b 0.322 +0.192 −0.206, a/R★ 16.03 +0.66 −0.61.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 2755 m/s, mass < 32.06 M Jup (95%), e held.

![Kepler-135 c folded, Kepler](figures/Kepler-135_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-135 b, Kepler-135 c subtracted; 45,591 points over 1684.05 d, white noise 2205 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.36921 d | 17600 | 4 | 36.46 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 7, -16.8σ; another planet's transit or a gap's edge?)) |
| 60.9128 d | 17580 | 4 | 36.45 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, -16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.8σ; odd/even depths differ by 23.7σ (6208 and 29047 ppm): an eclipsing binary at 121.8256 d?) |
| 69.16275 d | 17530 | 4 | 35.34 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 10, -17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.6σ; odd/even depths differ by 24.6σ (29047 and 4638 ppm): an eclipsing binary at 138.3255 d?) |
| 70.32142 d | 14820 | 4.75 | 32.52 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, -15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ; odd/even depths differ by 21.5σ (24033 and 4442 ppm): an eclipsing binary at 140.6428 d?) |
| 83.10713 d | 14820 | 4.75 | 32.52 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, -15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ; odd/even depths differ by 21.5σ (24033 and 4442 ppm): an eclipsing binary at 166.2143 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-135 b, Kepler-135 c subtracted; 228,862 points over 1470.42 d, white noise 97.94 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.057163 d | 25.99 | 0.91 | 5.574 | 29 | alias |
| 4.151429 d | 14.35 | 2.66 | 5.26 | 302 | alias |
| 2.913545 d | 21 | 0.887 | 5.242 | 40 | alias |
| 1.155294 d | 22.27 | 0.295 | 5.078 | 103 | alias |
| 2.114672 d | 9.141 | 2.94 | 4.941 | 597 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-135 b, Kepler-135 c subtracted; 274,531 points over 5413.9 d, white noise 99.94 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.88758 d | 32.76 | 5.48 | 5.129 | 29 | alias |
| 27.99894 d | 38.14 | 2.23 | 5.074 | 52 | candidate (one transit deviates (epoch 192, -13.6σ; another planet's transit or a gap's edge?)) |
| 54.79076 d | 43.25 | 3.41 | 4.858 | 25 | alias |
| 40.29896 d | 35.03 | 3.6 | 4.779 | 36 | alias |
| 27.71617 d | 40.98 | 1.59 | 4.611 | 52 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

