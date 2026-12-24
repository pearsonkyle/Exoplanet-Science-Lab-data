# Kepler-909

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159096688 | 11 | 30 min, 2 min | 156,794 | 2458683 to 2460559 |
| Kepler | kplr009015738 | 10 | 29 min, 59 s | 134,651 | 2455003 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.84 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-909 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 1.88) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 21.2) | — | 0.01220 +0.00044 −0.00039 | 87.74 +0.11 −0.13 | 0.851 +0.018 −0.019 | 21.50 +0.72 −0.77 | 2.717 +0.111 −0.105 | 149 +11 −9 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 57 transits folded at one period: T0 2455696.92189 ± 0.00196, P 13.9328951 ± 0.0000682 d, 122 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 1164 m/s, mass < 15.56 M Jup (95%), e held.

![Kepler-909 b folded, Kepler](figures/Kepler-909_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-909 b subtracted; 156,057 points over 1875.82 d, white noise 1908 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.92315 d | 903.8 | 7.54 | 7.712 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 78.83281 d | 2227 | 0.962 | 7.613 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 91.615 d | 1068 | 4.18 | 7.391 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 92.75519 d | 1634 | 2.13 | 7.28 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 48.17838 d | 512.3 | 4.51 | 6.563 | 6 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 37, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-909 b subtracted; 134,025 points over 1388.16 d, white noise 55.28 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.5583 d | 208.7 | 0.735 | 9.289 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 16, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 4.0σ (122 and 306 ppm): an eclipsing binary at 161.1166 d?) |
| 55.64003 d | 165.3 | 0.535 | 7.785 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 23, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 5.0σ (269 and 57 ppm): an eclipsing binary at 111.2801 d?) |
| 40.29785 d | 140.9 | 0.521 | 7.573 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 79.4; odd/even depths differ by 9.1σ; odd/even depths differ by 5.6σ (44 and 256 ppm): an eclipsing binary at 80.5957 d?) |
| 26.85588 d | 53.9 | 1.59 | 5.92 | 27 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 10.7) |
| 5.752935 d | 14.31 | 5.98 | 5.82 | 117 | alias (inconsistent depths: χ²/dof 3.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-909 b subtracted; 290,134 points over 5556.44 d, white noise 259.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.63642 d | 35.58 | 8.85 | 9.157 | 29 | alias (inconsistent depths: χ²/dof 5.1) |
| 80.56568 d | 86.36 | 2.95 | 8.786 | 14 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 26.7; odd/even transits offset by 78.5 min (6.9σ): an eccentric eclipsing binary at 161.1314 d?) |
| 40.29736 d | 122.6 | 0.822 | 8.777 | 9 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 19.8; odd/even depths differ by 9.9σ; odd/even depths differ by 6.3σ (39 and 208 ppm): an eclipsing binary at 80.5947 d?) |
| 47.7175 d | 47.52 | 7.09 | 7.979 | 19 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 27, 14.8σ; another planet's transit or a gap's edge?)) |
| 5.752917 d | 14.37 | 5.98 | 7.38 | 166 | threshold (inconsistent depths: χ²/dof 3.6) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

