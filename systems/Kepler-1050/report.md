# Kepler-1050

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48216453 | 11 | 30 min, 10 min, 2 min | 84,570 | 2458683 to 2460559 |
| Kepler | kplr011069176 | 24 | 29 min, 59 s | 539,585 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 4.296 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1050 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 16.3) | — | 0.01118 +0.00036 −0.00040 | 89.41 +0.38 −0.31 | 0.278 +0.136 −0.172 | 26.79 +0.92 −1.00 | 4.233 +0.131 −0.124 | 125 +8 −9 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455668.45610 ± 0.00389, P 15.3788236 ± 0.000144 d, 116 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.496 +0.183 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.01067 +0.00067 −0.00065, i 89.49 +0.35 −0.39°, b 0.237 +0.177 −0.164, a/R★ 26.55 +1.04 −1.02.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1805 m/s, mass < 23.78 M Jup (95%), e held.

![Kepler-1050 b folded, Kepler](figures/Kepler-1050_b_kepler_fold.svg)

## Kepler-1050 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 14.8) | — | 0.01250 +0.00049 −0.00050 | 88.89 +0.15 −0.12 | 0.643 +0.052 −0.067 | 33.14 +1.38 −1.28 | 3.804 +0.187 −0.168 | 156 +13 −12 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455679.52330 ± 0.0032, P 21.1288962 ± 0.000163 d, 142 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.496 +0.183 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.01206 +0.00069 −0.00067, i 88.81 +0.15 −0.12°, b 0.683 +0.052 −0.068, a/R★ 32.81 +1.29 −1.26.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 4229 m/s, mass < 62.84 M Jup (95%), e held.

![Kepler-1050 c folded, Kepler](figures/Kepler-1050_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1050 b, Kepler-1050 c subtracted; 84,085 points over 1875.84 d, white noise 3264 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.0597 d | 390600 | 0.343 | 117.1 | 1 | residue (1 transit with data) |
| 89.03182 d | 386500 | 0.343 | 116.4 | 1 | residue (1 transit with data) |
| 59.35454 d | 386500 | 0.343 | 116.4 | 1 | residue (1 transit with data) |
| 71.28802 d | 344000 | 0.343 | 109.8 | 0 | residue (0 transits with data) |
| 98.47214 d | 154400 | 0.343 | 73.7 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1050 b, Kepler-1050 c subtracted; 537,766 points over 1437.39 d, white noise 129.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.88505 d | 131.1 | 8.48 | 11.3 | 18 | threshold (inconsistent depths: χ²/dof 25.8; odd/even depths differ by 7.0σ; odd/even depths differ by 7.2σ (45 and 210 ppm): an eclipsing binary at 153.7701 d?) |
| 84.37476 d | 123.4 | 8.74 | 9.866 | 14 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 20.5; odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (190 and 80 ppm): an eclipsing binary at 168.7495 d?) |
| 69.27651 d | 100.4 | 11.9 | 9.722 | 16 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 24.7; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (128 and 65 ppm): an eclipsing binary at 138.5530 d?) |
| 88.43661 d | 90.23 | 15.1 | 9.484 | 14 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 14.5; odd/even depths differ by 3.8σ; odd/even depths differ by 4.2σ (53 and 132 ppm): an eclipsing binary at 176.8732 d?) |
| 50.01174 d | 85.41 | 8.67 | 8.973 | 25 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 13.9; odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (161 and 30 ppm): an eclipsing binary at 100.0235 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1050 b, Kepler-1050 c subtracted; 621,846 points over 5605.67 d, white noise 396.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.8854 d | 130.6 | 8.48 | 12.52 | 23 | threshold (inconsistent depths: χ²/dof 24.5; odd/even depths differ by 7.9σ; odd/even depths differ by 8.1σ (44 and 210 ppm): an eclipsing binary at 153.7708 d?) |
| 84.37882 d | 129.6 | 8.06 | 11 | 17 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 20.5; odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (201 and 83 ppm): an eclipsing binary at 168.7576 d?) |
| 90.479 d | 146.1 | 7.04 | 10.12 | 15 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 16.4; odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (62 and 211 ppm): an eclipsing binary at 180.9580 d?) |
| 69.31603 d | 149.5 | 4.45 | 10.01 | 21 | alias (inconsistent depths: χ²/dof 17.7) |
| 38.44138 d | 72.01 | 8.63 | 9.821 | 42 | alias (inconsistent depths: χ²/dof 14.9; odd/even depths differ by 7.8σ; odd/even depths differ by 7.8σ (15 and 128 ppm): an eclipsing binary at 76.8828 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

