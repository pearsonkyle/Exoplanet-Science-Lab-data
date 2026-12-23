# Kepler-222

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158625100 | 5 | 2 min | 78,854 | 2460313 to 2460559 |
| Kepler | kplr010002866 | 23 | 29 min, 59 s | 509,555 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 28.18 ppt. ZTF g: 10.95 d in 3 of 16 seasons, rms beyond its errors 9.103 mmag (an upper bound). Rotation period: **10.95 d** (ZTF g).

## Kepler-222 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 295 | folded (SNR 78.1) | — | 0.03461 +0.00042 −0.00041 | 86.81 +0.25 −0.25 | 0.702 +0.028 −0.030 | 12.59 +0.50 −0.48 | 1.820 +0.020 −0.021 | 1198 +30 −28 | ok, 293 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 325 transits folded at one period: T0 2455695.56146 ± 0.0015, P 3.9369948 ± 0.000014 d, 1090 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 82 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.350 +0.256 −0.264 g/cm³, every a/R★ from it): Rp/R★ 0.03499 +0.00071 −0.00067, i 86.76 +0.26 −0.28°, b 0.703 +0.034 −0.033, a/R★ 12.44 +0.44 −0.48.

**Velocities:** no velocities.

![Kepler-222 b folded, Kepler](figures/Kepler-222_b_kepler_fold.svg)

## Kepler-222 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 5.01) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | 110 | 4.41 | 0.05339 +0.00132 −0.00148 | 87.73 +0.11 −0.10 | 0.909 +0.010 −0.012 | 22.92 +0.88 −0.79 | 1.791 +0.039 −0.042 | 2850 +143 −156 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.01; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**All missions on one line:** 110 times over 3.9 yr; T0 2455692.122606 ± 0.000325, P 10.08880288 ± 8.0e-6 d; χ²ᵣ 1.325, scatter 5.257 min (median error 4.41 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1548 ± 1330 ms/yr (ΔBIC 2.914).

![O − C of Kepler-222 c](figures/Kepler-222_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.350 +0.256 −0.264 g/cm³, every a/R★ from it): Rp/R★ 0.05158 +0.00125 −0.00113, i 87.77 +0.10 −0.12°, b 0.907 +0.011 −0.010, a/R★ 23.30 +0.82 −0.91.

**Velocities:** no velocities.

![Kepler-222 c folded, Kepler](figures/Kepler-222_c_kepler_fold.svg)

## Kepler-222 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.7) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | 37 | 6.38 | 0.03924 +0.00076 −0.00075 | 89.63 +0.22 −0.16 | 0.300 +0.114 −0.176 | 46.80 +1.68 −1.99 | 4.556 +0.068 −0.061 | 1540 +60 −59 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.7; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.9 yr; T0 2455758.044608 ± 0.001470, P 28.08198644 ± 1.1e-4 d; χ²ᵣ 4.473, scatter 22.08 min (median error 6.38 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9415 ± 18800 ms/yr (ΔBIC 2.494).

![O − C of Kepler-222 d](figures/Kepler-222_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.350 +0.256 −0.264 g/cm³, every a/R★ from it): Rp/R★ 0.03903 +0.00085 −0.00080, i 89.59 +0.21 −0.15°, b 0.326 +0.105 −0.166, a/R★ 46.10 +1.61 −1.80.

**Velocities:** no velocities.

![Kepler-222 d folded, Kepler](figures/Kepler-222_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-222 b, Kepler-222 c, Kepler-222 d subtracted; 78,392 points over 246.343 d, white noise 24680 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.05369 d | 15720 | 0.953 | 6.464 | 4 | residue (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, 3.1σ; another planet's transit or a gap's edge?)) |
| 37.44793 d | 15130 | 1.03 | 6.399 | 4 | residue (single event: one transit carries 77% of the SNR²) |
| 56.60004 d | 17540 | 1.78 | 6.236 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 18.72648 d | 10810 | 1.27 | 6.137 | 6 | residue (single event: one transit carries 73% of the SNR²) |
| 20.96026 d | 14620 | 1.03 | 6.051 | 4 | alias (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-222 b, Kepler-222 c, Kepler-222 d subtracted; 508,152 points over 1459.45 d, white noise 349.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.7285 d | 360.8 | 5.86 | 10.37 | 14 | threshold (inconsistent depths: χ²/dof 13.8) |
| 98.39647 d | 429.9 | 6.34 | 10.3 | 9 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 28.0; odd/even depths differ by 3.6σ; odd/even depths differ by 4.1σ (678 and 320 ppm): an eclipsing binary at 196.7929 d?; odd/even transits offset by -84.0 min (3.4σ): an eccentric eclipsing binary at 196.7929 d?) |
| 56.78376 d | 240.4 | 7.96 | 10.14 | 23 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 17.3) |
| 77.61382 d | 393.1 | 5 | 9.623 | 13 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 23.2; odd/even depths differ by 3.0σ; odd/even depths differ by 3.1σ (246 and 500 ppm): an eclipsing binary at 155.2276 d?) |
| 79.50158 d | 322.8 | 5.9 | 9.609 | 16 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 19.8; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (204 and 417 ppm): an eclipsing binary at 159.0032 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-222 b, Kepler-222 c, Kepler-222 d subtracted; 586,742 points over 5594.69 d, white noise 354.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.72898 d | 361.2 | 5.86 | 10.64 | 14 | threshold (inconsistent depths: χ²/dof 13.7) |
| 98.39176 d | 359.3 | 8.8 | 10.54 | 11 | candidate (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 26.9; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (544 and 306 ppm): an eclipsing binary at 196.7835 d?; secondary eclipse at phase 0.441, 59% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 56.7833 d | 245 | 7.63 | 10.49 | 25 | threshold (inconsistent depths: χ²/dof 16.5) |
| 83.84368 d | 330.5 | 7.07 | 9.849 | 14 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 21.4; odd/even transits offset by -131.8 min (3.5σ): an eccentric eclipsing binary at 167.6874 d?) |
| 77.61437 d | 391 | 5 | 9.766 | 15 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 19.9; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (248 and 494 ppm): an eclipsing binary at 155.2287 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

