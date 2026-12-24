# Kepler-220

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159759306 | 9 | 30 min, 2 min | 126,580 | 2458683 to 2460559 |
| Kepler | kplr009950612 | 22 | 29 min, 59 s | 525,330 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 4.392 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 7.109 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 8.765 mmag (an upper bound).

## Kepler-220 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 257 | folded (SNR 31.6) | — | 0.01245 +0.00029 −0.00028 | 86.96 +0.22 −0.20 | 0.750 +0.023 −0.031 | 14.12 +0.49 −0.48 | 1.536 +0.045 −0.041 | 155 +7 −7 | ok, 257 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 283 transits folded at one period: T0 2455690.59447 ± 0.00137, P 4.1598189 ± 0.0000137 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.024 +0.260 −0.220 g/cm³, every a/R★ from it): Rp/R★ 0.01273 +0.00075 −0.00076, i 86.90 +0.25 −0.22°, b 0.762 +0.041 −0.057, a/R★ 14.04 +0.39 −0.35.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 925.9 m/s, mass < 6.021 M Jup (95%), e held.

![Kepler-220 b folded, Kepler](figures/Kepler-220_b_kepler_fold.svg)

## Kepler-220 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.13) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | 110 | 4.2 | 0.02615 +0.00045 −0.00043 | 87.85 +0.09 −0.09 | 0.880 +0.009 −0.011 | 23.44 +0.76 −0.70 | 1.556 +0.021 −0.025 | 684 +24 −22 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.13; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 110 times over 4.0 yr; T0 2455645.442564 ± 0.000253, P 9.03418478 ± 5.9e-6 d; χ²ᵣ 1.118, scatter 4.548 min (median error 4.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1458 ± 973 ms/yr (ΔBIC 2.191).

![O − C of Kepler-220 c](figures/Kepler-220_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.024 +0.260 −0.220 g/cm³, every a/R★ from it): Rp/R★ 0.02552 +0.00063 −0.00066, i 87.87 +0.08 −0.07°, b 0.875 +0.011 −0.011, a/R★ 23.54 +0.66 −0.58.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 848.4 m/s, mass < 7.155 M Jup (95%), e held.

![Kepler-220 c folded, Kepler](figures/Kepler-220_c_kepler_fold.svg)

## Kepler-220 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 20.5) | — | 0.01114 +0.00037 −0.00033 | 89.66 +0.18 −0.14 | 0.297 +0.109 −0.155 | 50.83 +1.63 −1.63 | 4.069 +0.105 −0.098 | 124 +8 −7 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 45 transits folded at one period: T0 2455682.97954 ± 0.00347, P 28.1221545 ± 0.000233 d, 127 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.024 +0.260 −0.220 g/cm³, every a/R★ from it): Rp/R★ 0.01138 +0.00050 −0.00058, i 89.79 +0.14 −0.16°, b 0.184 +0.138 −0.118, a/R★ 50.19 +1.40 −1.24.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 2635 m/s, mass < 32.8 M Jup (95%), e held.

![Kepler-220 d folded, Kepler](figures/Kepler-220_d_kepler_fold.svg)

## Kepler-220 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.86) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 21 | 10.2 | 0.01763 +0.00031 −0.00029 | 89.91 +0.06 −0.09 | 0.105 +0.101 −0.068 | 67.32 +1.15 −1.23 | 5.251 +0.084 −0.081 | 311 +11 −10 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.86; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.4 yr; T0 2455734.009576 ± 0.002730, P 45.90294732 ± 3.4e-4 d; χ²ᵣ 3.275, scatter 28.32 min (median error 10.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 25050 ± 63700 ms/yr (ΔBIC 2.538).

![O − C of Kepler-220 e](figures/Kepler-220_e_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.024 +0.260 −0.220 g/cm³, every a/R★ from it): Rp/R★ 0.01742 +0.00060 −0.00056, i 89.75 +0.13 −0.09°, b 0.311 +0.101 −0.151, a/R★ 69.58 +1.94 −1.72.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1613 m/s, mass < 23.24 M Jup (95%), e held.

![Kepler-220 e folded, Kepler](figures/Kepler-220_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-220 b, Kepler-220 c, Kepler-220 d, Kepler-220 e subtracted; 126,052 points over 1875.84 d, white noise 4172 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.99241 d | 5281 | 1.31 | 8.538 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 85.889 d | 5054 | 0.799 | 8.171 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 87.60066 d | 5009 | 0.867 | 7.747 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 63.59221 d | 5011 | 1.11 | 7.745 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 34.05857 d | 3098 | 2 | 7.545 | 3 | alias (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-220 b, Kepler-220 c, Kepler-220 d, Kepler-220 e subtracted; 523,568 points over 1450.04 d, white noise 101.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.85. Listed: 92.97889 d (370 ppm, SNR 13.13, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.97889 d | 370 | 0.746 | 13.13 | 5 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 99.5) |
| 89.16383 d | 104.7 | 5.53 | 10.84 | 11 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 33.5; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (143 and 75 ppm): an eclipsing binary at 178.3277 d?) |
| 76.92097 d | 174.9 | 2.25 | 10.52 | 11 | threshold (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 30.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.8σ (291 and 144 ppm): an eclipsing binary at 153.8419 d?) |
| 73.16228 d | 97.14 | 4.07 | 10.28 | 16 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 24.3; odd/even depths differ by 7.0σ; odd/even depths differ by 7.3σ (39 and 178 ppm): an eclipsing binary at 146.3246 d?) |
| 46.49772 d | 164.2 | 1.11 | 10.12 | 11 | residue (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 32.2; odd/even depths differ by 5.0σ; odd/even depths differ by 3.7σ (223 and 103 ppm): an eclipsing binary at 92.9954 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-220 b, Kepler-220 c, Kepler-220 d, Kepler-220 e subtracted; 649,637 points over 5594.69 d, white noise 477.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.98261 d | 305.9 | 0.836 | 12.27 | 5 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 101.2; odd/even depths differ by 3.2σ (263 and 433 ppm): an eclipsing binary at 185.9652 d?) |
| 76.92126 d | 183.7 | 2.25 | 11.34 | 16 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 25.1; odd/even depths differ by 4.7σ; odd/even depths differ by 5.0σ (331 and 143 ppm): an eclipsing binary at 153.8425 d?; odd/even transits offset by 13.6 min (3.6σ): an eccentric eclipsing binary at 153.8425 d?) |
| 89.16496 d | 101.1 | 6 | 10.89 | 13 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 29.0; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (137 and 71 ppm): an eclipsing binary at 178.3299 d?) |
| 46.49767 d | 166.8 | 1.11 | 10.54 | 15 | residue (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 24.2; odd/even depths differ by 5.2σ; odd/even depths differ by 3.9σ (226 and 103 ppm): an eclipsing binary at 92.9953 d?) |
| 73.16234 d | 103.4 | 3.75 | 10.41 | 20 | candidate (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 19.0; odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (42 and 182 ppm): an eclipsing binary at 146.3247 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

