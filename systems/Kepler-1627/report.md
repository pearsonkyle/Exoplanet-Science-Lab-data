# Kepler-1627

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120105470 | 9 | 30 min, 2 min | 124,716 | 2458683 to 2460533 |
| Kepler | kplr006184894 | 15 | 29 min, 59 s | 173,606 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 2.63 d in 7 of 7 sectors; 5-95 % range 31.17 ppt. ZTF g: 5.221 d in 1 of 8 seasons (not reliable), rms beyond its errors 30.06 mmag (an upper bound). ZTF r: 5.212 d in 1 of 9 seasons (not reliable), rms beyond its errors 19.45 mmag (an upper bound). Rotation period: **2.63 d** (TESS).

## Kepler-1627 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 4.45) | — | — | — | — | — | — | — | not run |
| Kepler | 134 | folded (SNR 11.6) | — | 0.03542 +0.00206 −0.00191 | 88.53 +0.81 −0.59 | 0.470 +0.142 −0.241 | 18.22 +1.56 −1.56 | 2.781 +0.138 −0.144 | 1255 +150 −132 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 148 transits folded at one period: T0 2455674.06738 ± 0.00173, P 7.2026649 ± 0.0000301 d, 1270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 9880 m/s, mass < 91.53 M Jup (95%), e held.

![Kepler-1627 b folded, Kepler](figures/Kepler-1627_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1627 b subtracted; 124,038 points over 1849.77 d, white noise 4480 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.2254 d | 7402 | 19.4 | 12.2 | 3 | residue (single event: one transit carries 51% of the SNR²) |
| 69.30167 d | 6842 | 17.9 | 9.982 | 3 | residue (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 4, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 5.0σ (8498 and 779 ppm): an eclipsing binary at 138.6033 d?) |
| 2.597759 d | 1677 | 10 | 9.856 | 89 | alias (inconsistent depths: χ²/dof 2.1) |
| 46.21005 d | 5533 | 21.1 | 9.742 | 4 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 15, -4.0σ; another planet's transit or a gap's edge?)) |
| 92.42011 d | 5533 | 21.1 | 9.742 | 4 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 7, -4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1627 b subtracted; 172,724 points over 1437.38 d, white noise 284.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.600812 d | 1134 | 9.98 | 21.34 | 376 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.453, 36% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 1.298161 d | 555.3 | 13.2 | 16.86 | 749 | threshold (inconsistent depths: χ²/dof 2.5; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (681 and 471 ppm): an eclipsing binary at 2.5963 d?; odd/even transits offset by -154.9 min (4.6σ): an eccentric eclipsing binary at 2.5963 d?) |
| 7.802763 d | 1301 | 13.2 | 16.14 | 123 | alias (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.318, 77% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 5.201465 d | 1005 | 12.6 | 15.01 | 190 | alias (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.521, 103% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 93.63227 d | 4378 | 6.97 | 12.7 | 11 | residue (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 11.8; odd/even depths differ by 5.1σ; odd/even depths differ by 5.0σ (1891 and 5599 ppm): an eclipsing binary at 187.2645 d?; secondary eclipse at phase 0.692, 94% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1627 b subtracted; 296,463 points over 5579.6 d, white noise 347.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.600535 d | 1194 | 3.74 | 20.82 | 457 | variability (inconsistent depths: χ²/dof 2.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (1389 and 1004 ppm): an eclipsing binary at 5.2011 d?; secondary eclipse at phase 0.910, 82% of the transit's depth (SNR 17.1): a companion that bright is a star (eclipsing binary)) |
| 5.201325 d | 1442 | 4.71 | 18.35 | 229 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.447, 73% of the transit's depth (SNR 13.5): a companion that bright is a star (eclipsing binary)) |
| 1.298227 d | 752.9 | 2.98 | 17.79 | 910 | variability (inconsistent depths: χ²/dof 2.8; odd/even transits offset by -155.4 min (14.1σ): an eccentric eclipsing binary at 2.5965 d?; secondary eclipse at phase 0.845, 64% of the transit's depth (SNR 11.3): a companion that bright is a star (eclipsing binary)) |
| 7.8028 d | 1593 | 5.39 | 16.75 | 149 | alias (inconsistent depths: χ²/dof 2.4; odd/even depths differ by 3.3σ; odd/even transits offset by 121.3 min (4.3σ): an eccentric eclipsing binary at 15.6056 d?; secondary eclipse at phase 0.657, 80% of the transit's depth (SNR 13.6): a companion that bright is a star (eclipsing binary)) |
| 93.6354 d | 4370 | 6.97 | 14.71 | 12 | residue (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 15.4; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (1837 and 5620 ppm): an eclipsing binary at 187.2708 d?; secondary eclipse at phase 0.692, 94% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

