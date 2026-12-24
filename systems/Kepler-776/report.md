# Kepler-776

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121114760 | 2 | 2 min | 31,061 | 2460480 to 2460533 |
| Kepler | kplr006272413 | 22 | 29 min, 59 s | 456,844 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 31.98 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.306 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.906 mmag (an upper bound).

## Kepler-776 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |
| Kepler | 259 | folded (SNR 13.9) | — | 0.01650 +0.00071 −0.00069 | 86.92 +0.25 −0.25 | 0.772 +0.031 −0.043 | 14.27 +0.59 −0.59 | 1.729 +0.110 −0.068 | 272 +24 −22 | ok, 255 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 281 transits folded at one period: T0 2455696.08317 ± 0.00144, P 4.8972232 ± 0.0000167 d, 217 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-776 b folded, Kepler](figures/Kepler-776_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-776 b subtracted; 30,872 points over 53.2489 d, white noise 27600 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.444615 d | 5814 | 1.24 | 5.769 | 28 | candidate |
| 3.64597 d | 10100 | 0.908 | 5.698 | 12 | alias |
| 0.977337 d | 4406 | 1.18 | 5.351 | 45 | alias |
| 1.251777 d | 8041 | 0.444 | 5.265 | 34 | candidate |
| 2.857891 d | 10790 | 0.493 | 5.237 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-776 b subtracted; 455,790 points over 1459.41 d, white noise 421.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.14859 d | 1221 | 1.28 | 16.82 | 8 | threshold (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 144.9; odd/even depths differ by 4.7σ) |
| 42.58129 d | 960.5 | 0.832 | 14.54 | 7 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 163.0; odd/even depths differ by 15.9σ; odd/even depths differ by 10.2σ (318 and 1671 ppm): an eclipsing binary at 85.1626 d?) |
| 72.32332 d | 837.3 | 1.71 | 13.96 | 17 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 51.6) |
| 89.5038 d | 699.2 | 2.16 | 12.26 | 15 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 46.1; odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (550 and 961 ppm): an eclipsing binary at 179.0076 d?; odd/even transits offset by 36.1 min (3.4σ): an eccentric eclipsing binary at 179.0076 d?) |
| 28.38122 d | 439.3 | 1.25 | 10.25 | 28 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 45.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-776 b subtracted; 486,831 points over 5568.63 d, white noise 423.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.1487 d | 1243 | 1.3 | 17.43 | 10 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 126.6) |
| 72.32325 d | 1145 | 1.01 | 14.37 | 5 | threshold (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 113.2) |
| 42.5796 d | 663.5 | 1.32 | 13.29 | 26 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 56.2; odd/even depths differ by 11.8σ; odd/even depths differ by 9.7σ (195 and 1167 ppm): an eclipsing binary at 85.1592 d?) |
| 89.44829 d | 867.1 | 1.56 | 12.77 | 15 | threshold (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 48.8; odd/even depths differ by 4.5σ; odd/even depths differ by 4.7σ (576 and 1220 ppm): an eclipsing binary at 178.8966 d?) |
| 28.3823 d | 600.2 | 0.901 | 10.76 | 13 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 109.7; odd/even depths differ by 3.6σ) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

