# Kepler-808

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26417717 | 4 | 2 min | 66,967 | 2460313 to 2460559 |
| Kepler | kplr010975146 | 22 | 29 min, 59 s | 456,848 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 11.07 ppt. ZTF r: no period in 9 seasons, rms beyond its errors 2.469 mmag (an upper bound).

## Kepler-808 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 2009 | folded (SNR 83.6) | — | 0.01859 +0.00046 −0.00048 | 84.85 +2.33 −1.91 | 0.362 +0.112 −0.158 | 4.03 +0.16 −0.18 | 1.153 +0.023 −0.020 | 346 +17 −18 | ok, 662 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2152 transits folded at one period: T0 2455694.23819 ± 0.000937, P 0.6313310 ± 0.0000014 d, 379 ppm in the fold.

Kepler fit: 662 of 1984 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 26940 m/s, mass < 104.9 M Jup (95%), e held.

![Kepler-808 b folded, Kepler](figures/Kepler-808_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-808 b subtracted; 66,595 points over 246.343 d, white noise 10990 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 9.02. Listed: 54.05738 d (21170 ppm, SNR 8.744, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.1072 d | 62520 | 2.08 | 40.24 | 1 | threshold (1 transit with data; odd/even depths differ by 15.1σ (62521 and 14551 ppm): an eclipsing binary at 122.2144 d?; odd/even transits offset by 60.1 min (9.2σ): an eccentric eclipsing binary at 122.2144 d?) |
| 66.02514 d | 62490 | 2.08 | 40.23 | 1 | alias (1 transit with data; odd/even depths differ by 20.0σ (6301 and 62521 ppm): an eclipsing binary at 132.0503 d?) |
| 62.86948 d | 36780 | 2.26 | 33.12 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 24.0σ; odd/even depths differ by 24.0σ (59848 and 6091 ppm): an eclipsing binary at 125.7390 d?) |
| 65.00382 d | 38420 | 2.08 | 32.71 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.7σ; odd/even depths differ by 23.7σ (62521 and 6372 ppm): an eclipsing binary at 130.0076 d?) |
| 52.08225 d | 38960 | 2.08 | 32.55 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -18.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.6σ; odd/even depths differ by 23.7σ (62521 and 4850 ppm): an eclipsing binary at 104.1645 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-808 b subtracted; 455,844 points over 1459.45 d, white noise 210.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9333838 d | 60.87 | 4.92 | 24 | 1378 | threshold (inconsistent depths: χ²/dof 1.3) |
| 1.866827 d | 60.88 | 5.24 | 17.76 | 690 | residue (one transit deviates (epoch 427, 6.2σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.526, 87% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 2.800198 d | 66.94 | 4.23 | 13.68 | 456 | alias (secondary eclipse at phase 0.325, 94% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |
| 4.667277 d | 68.52 | 5.51 | 12.99 | 272 | residue (secondary eclipse at phase 0.796, 85% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 3.73351 d | 62.71 | 5.11 | 12.7 | 344 | alias (secondary eclipse at phase 0.257, 97% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-808 b subtracted; 522,652 points over 5594.69 d, white noise 213.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.21816 d | 287.3 | 2.66 | 7.798 | 14 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 8, 8.3σ; another planet's transit or a gap's edge?)) |
| 27.06989 d | 75.77 | 7.07 | 7.45 | 50 | residue |
| 57.86658 d | 102 | 7.91 | 7.229 | 23 | residue |
| 83.95683 d | 162.8 | 4.51 | 6.647 | 16 | residue |
| 55.06602 d | 138.6 | 3.89 | 6.365 | 24 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

