# K2-102

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175262071 | 5 | 2 min, 3 min | 63,576 | 2459500 to 2461062 |
| K2 | ktwo211970147 | 3 | 29 min, 59 s | 189,882 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 5.615 d in 1 of 5 sectors (not reliable); 5-95 % range 6.388 ppt. ZTF g: no period in 7 seasons, rms beyond its errors 8.259 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 7.564 mmag (an upper bound).

## K2-102 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| K2 | 21 | folded (SNR 9.52) | — | 0.01749 +0.00037 −0.00065 | 89.06 +0.35 −0.25 | 0.423 +0.101 −0.149 | 25.57 +1.07 −1.03 | 2.736 +0.133 −0.121 | 306 +13 −22 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 23 transits folded at one period: T0 2457724.66954 ± 0.0021, P 9.9181256 ± 0.0000619 d, 298 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 2657 m/s, mass < 24.4 M Jup (95%), e held.

![K2-102 b folded, K2](figures/K2-102_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-102 b subtracted; 63,338 points over 1561.85 d, white noise 4149 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.48307 d | 2972 | 3.28 | 7.169 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 26.50926 d | 1776 | 3.53 | 6.753 | 4 | candidate |
| 13.14554 d | 2961 | 3.28 | 6.523 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 6.097461 d | 1628 | 0.758 | 5.95 | 15 | candidate |
| 4.815946 d | 742.9 | 2.37 | 5.793 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-102 b subtracted; 189,145 points over 1162.73 d, white noise 323.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.61244 d | 9618 | 1.85 | 68.95 | 1 | threshold (1 transit with data; odd/even depths differ by 38.8σ (323 and 9598 ppm): an eclipsing binary at 137.2249 d?) |
| 94.80956 d | 9551 | 1.89 | 68.54 | 1 | alias (1 transit with data; odd/even depths differ by 40.6σ (663 and 9544 ppm): an eclipsing binary at 189.6191 d?) |
| 97.7451 d | 9543 | 1.91 | 68.45 | 1 | alias (1 transit with data; odd/even depths differ by 32.6σ (664 and 9541 ppm): an eclipsing binary at 195.4902 d?) |
| 67.71301 d | 6502 | 1.56 | 58.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -32.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 40.4σ; odd/even depths differ by 44.5σ (9859 and 701 ppm): an eclipsing binary at 135.4260 d?) |
| 48.10604 d | 4321 | 1.51 | 47.4 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 38.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.5σ (4655 and 870 ppm): an eclipsing binary at 96.2121 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-102 b subtracted; 252,483 points over 3922.59 d, white noise 3829 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 24.4. Listed: 68.60592 d (9640 ppm, SNR 151.1, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.74312 d | 9625 | 1.76 | 152.6 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.4σ (730 and 9626 ppm): an eclipsing binary at 195.4862 d?; odd/even transits offset by -60.3 min (19.1σ): an eccentric eclipsing binary at 195.4862 d?) |
| 68.60592 d | 9640 | 1.7 | 151.1 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.2σ; odd/even depths differ by 71.9σ (337 and 9757 ppm): an eclipsing binary at 137.2118 d?) |
| 94.79837 d | 9353 | 1.74 | 149.1 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -24.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.1σ; odd/even depths differ by 93.1σ (658 and 9690 ppm): an eclipsing binary at 189.5967 d?) |
| 67.714 d | 6433 | 1.56 | 125.3 | 4 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 2592.4; odd/even depths differ by 86.4σ; odd/even depths differ by 104.0σ (9751 and 708 ppm): an eclipsing binary at 135.4280 d?; odd/even transits offset by 38.0 min (17.8σ): an eccentric eclipsing binary at 135.4280 d?; secondary eclipse at phase 0.671, 750 ppm (SNR 18.1): the planet's dayside, or an eclipsing binary) |
| 61.82718 d | 4084 | 1.51 | 101.1 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 81.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.4σ; odd/even depths differ by 47.4σ (615 and 5173 ppm): an eclipsing binary at 123.6544 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

