# Kepler-289

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273234825 | 6 | 2 min | 108,112 | 2458683 to 2460559 |
| Kepler | kplr007303287 | 24 | 29 min, 59 s | 633,040 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 15.86 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 5.755 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-289 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 13.8) | — | 0.02060 +0.00092 −0.00088 | 88.95 +0.04 −0.04 | 0.841 +0.016 −0.019 | 45.82 +0.96 −0.93 | 3.332 +0.142 −0.127 | 424 +39 −36 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455691.10934 ± 0.00261, P 34.5440334 ± 0.000214 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.464 +0.069 −0.059 g/cm³, every a/R★ from it): Rp/R★ 0.02047 +0.00074 −0.00087, i 88.92 +0.03 −0.02°, b 0.849 +0.013 −0.016, a/R★ 45.20 +0.70 −0.62.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 17770 m/s, mass < 364.4 M Jup (95%), e held.

![Kepler-289 b folded, Kepler](figures/Kepler-289_b_kepler_fold.svg)

## Kepler-289 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 11.5 | 0.10685 +0.00442 −0.00409 | 89.89 +0.07 −0.07 | 0.218 +0.130 −0.142 | 108.46 +2.19 −2.02 | 9.569 +0.228 −0.255 | 11417 +964 −857 | ok, 2 windows |
| Kepler | 9 | 9 | 1.85 | 0.10333 +0.00063 −0.00064 | 89.76 +0.02 −0.02 | 0.440 +0.033 −0.033 | 106.97 +1.71 −1.71 | 9.092 +0.035 −0.039 | 10676 +130 −131 | ok, 9 windows |

**All missions on one line:** 11 times over 14.5 yr; T0 2456076.582321 ± 0.001930, P 125.86469955 ± 5.8e-4 d; χ²ᵣ 35.75, scatter 13.11 min (median error 2.16 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -8284 ± 18600 ms/yr (ΔBIC -4.705).

![O − C of Kepler-289 c](figures/Kepler-289_c_oc.svg)

**Kepler and TESS in one fit** (Kepler 9 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.10333 +0.00062 −0.00062, i 89.76 +0.02 −0.02°, P 125.86469324 d (+9.9e-5 −1.0e-4), converged. Each mission alone: Kepler 0.103326 ± 0.000631, TESS 0.106848 ± 0.00425 (0.82σ apart).

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.464 +0.069 −0.059 g/cm³, every a/R★ from it): Rp/R★ 0.10326 +0.00056 −0.00065, i 89.76 +0.02 −0.02°, b 0.440 +0.026 −0.034, a/R★ 107.02 +1.67 −1.46.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 9901 m/s, mass < 301.1 M Jup (95%), e held.

**Long baseline:** 11 times over 14.47 yr (Kepler 9, TESS 2): dP/dt -8284 ± 19500 ms/yr (ΔBIC 2.217). No flag.

![All published times of Kepler-289 c](figures/Kepler-289_c_baseline.svg)

![Kepler-289 c folded, TESS](figures/Kepler-289_c_tess_fold.svg)

![Kepler-289 c folded, Kepler](figures/Kepler-289_c_kepler_fold.svg)

## Kepler-289 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.53) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | not recovered (fold SNR 5.82) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.82; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-289 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | not recovered (fold SNR 5.32) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.32; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-289 b, Kepler-289 c, Kepler-289 d, Kepler-289 e subtracted; 107,689 points over 1875.85 d, white noise 14640 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.59502 d | 18930 | 3.32 | 14.24 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ (3651 and 19093 ppm): an eclipsing binary at 159.1900 d?) |
| 93.64136 d | 18920 | 3.32 | 14.21 | 2 | unstable (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.9σ (9140 and 33190 ppm): an eclipsing binary at 187.2827 d?) |
| 83.78438 d | 18920 | 3.32 | 14.2 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.9σ (9140 and 33188 ppm): an eclipsing binary at 167.5688 d?) |
| 63.67613 d | 18900 | 3.32 | 14.19 | 2 | unstable (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.9σ (9140 and 33190 ppm): an eclipsing binary at 127.3523 d?) |
| 88.4393 d | 18890 | 3.32 | 14.18 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-289 b, Kepler-289 c, Kepler-289 d, Kepler-289 e subtracted; 630,943 points over 1459.46 d, white noise 193.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.04002 d | 330.6 | 7.51 | 12.12 | 20 | unstable (inconsistent depths: χ²/dof 25.5; odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (533 and 133 ppm): an eclipsing binary at 126.0800 d?) |
| 75.55035 d | 476 | 2.21 | 11.56 | 15 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 26.6; odd/even depths differ by 5.7σ; odd/even depths differ by 5.6σ (729 and 269 ppm): an eclipsing binary at 151.1007 d?) |
| 91.90448 d | 442.3 | 6.6 | 11.45 | 10 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 41.2; odd/even depths differ by 11.2σ; odd/even depths differ by 11.2σ (31 and 899 ppm): an eclipsing binary at 183.8090 d?) |
| 31.5223 d | 234.8 | 3.91 | 10.7 | 39 | alias (inconsistent depths: χ²/dof 16.2; odd/even depths differ by 9.7σ; odd/even depths differ by 9.5σ (447 and 29 ppm): an eclipsing binary at 63.0446 d?) |
| 34.56271 d | 220.2 | 7.55 | 10.57 | 33 | residue (inconsistent depths: χ²/dof 12.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-289 b, Kepler-289 c, Kepler-289 d, Kepler-289 e subtracted; 738,617 points over 5594.7 d, white noise 882.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.03997 d | 365.6 | 6.24 | 13.22 | 23 | residue (inconsistent depths: χ²/dof 23.5; odd/even depths differ by 8.0σ; odd/even depths differ by 7.9σ (587 and 151 ppm): an eclipsing binary at 126.0799 d?) |
| 75.54966 d | 503.5 | 1.87 | 11.96 | 18 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 22.8; odd/even depths differ by 6.3σ; odd/even depths differ by 6.0σ (787 and 283 ppm): an eclipsing binary at 151.0993 d?) |
| 91.90439 d | 430.5 | 7.04 | 11.69 | 13 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 32.0; odd/even depths differ by 11.4σ; odd/even depths differ by 11.4σ (30 and 874 ppm): an eclipsing binary at 183.8088 d?) |
| 56.43946 d | 470.2 | 1.19 | 10.73 | 14 | candidate (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 55.0; odd/even depths differ by 11.0σ; odd/even depths differ by 8.1σ (869 and 151 ppm): an eclipsing binary at 112.8789 d?) |
| 34.56032 d | 195.2 | 9.33 | 10.66 | 38 | residue (inconsistent depths: χ²/dof 13.4; odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (271 and 152 ppm): an eclipsing binary at 69.1206 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

