# Kepler-1651

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48353358 | 13 | 2 min, 30 min | 201,513 | 2458683 to 2460559 |
| Kepler | kplr010905746 | 13 | 29 min, 59 s | 377,468 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 2.243 d in 5 of 13 sectors; 5-95 % range 5.478 ppt. ZTF g: 36.38 d in 2 of 8 seasons, rms beyond its errors 14.21 mmag (an upper bound). ZTF r: 18.26 d in 2 of 8 seasons, rms beyond its errors 3.14 mmag (an upper bound). Rotation period: **2.243 d** (TESS).

## Kepler-1651 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | folded (SNR 14.1) | — | 0.03966 +0.00156 −0.00155 | 88.72 +0.17 −0.16 | 0.701 +0.051 −0.061 | 31.24 +1.82 −1.73 | 1.853 +0.072 −0.061 | 1573 +126 −120 | ok, 35 windows |
| Kepler | 46 | 44 | 2.65 | 0.03741 +0.00047 −0.00059 | 88.87 +0.16 −0.15 | 0.629 +0.046 −0.063 | 31.98 +1.81 −1.60 | 1.947 +0.019 −0.016 | 1399 +36 −43 | ok, 44 windows |

TESS: too shallow to time transit by transit; all 39 transits folded at one period: T0 2459624.25287 ± 0.00151, P 9.8786975 ± 0.0000276 d, 1390 ppm in the fold.

**All missions on one line:** 44 times over 3.9 yr; T0 2456156.849395 ± 0.000192, P 9.87865064 ± 8.6e-6 d; χ²ᵣ 0.94, scatter 2.733 min (median error 2.65 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1915 ± 1030 ms/yr (ΔBIC 0.359).

![O − C of Kepler-1651 b](figures/Kepler-1651_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 2077 m/s, mass < 14.59 M Jup (95%), e held.

![Kepler-1651 b folded, TESS](figures/Kepler-1651_b_tess_fold.svg)

![Kepler-1651 b folded, Kepler](figures/Kepler-1651_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1651 b subtracted; 200,614 points over 1875.85 d, white noise 3561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.64654 d | 1664 | 2.07 | 7.012 | 5 | alias |
| 89.99871 d | 5036 | 0.627 | 6.805 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 6.715002 d | 353.9 | 4.6 | 6.774 | 46 | candidate |
| 50.54392 d | 1914 | 1.46 | 6.763 | 5 | candidate |
| 85.41694 d | 2200 | 1.74 | 6.583 | 3 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1651 b subtracted; 376,088 points over 1437.39 d, white noise 410.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.239395 d | 88.51 | 11.3 | 16.42 | 208 | threshold (one transit deviates (epoch 529, -8.8σ; another planet's transit or a gap's edge?)) |
| 4.478521 d | 80.15 | 13 | 11.12 | 104 | alias (one transit deviates (epoch 264, -8.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.504, 109% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 6.717789 d | 87.37 | 11.6 | 9.332 | 69 | alias (one transit deviates (epoch 176, -8.2σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.347, 102% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 8.957567 d | 111 | 9.08 | 9.25 | 53 | alias (secondary eclipse at phase 0.753, 92% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 1.119789 d | 46.39 | 6.03 | 8.979 | 416 | alias (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 9.3σ; odd/even depths differ by 9.7σ (7 and 106 ppm): an eclipsing binary at 2.2396 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1651 b subtracted; 576,799 points over 5605.67 d, white noise 3307 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.239619 d | 120.8 | 2.53 | 23.56 | 338 | variability (inconsistent depths: χ²/dof 3.4; odd/even depths differ by 3.9σ; secondary eclipse at phase 0.071, 65% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 4.478943 d | 130.5 | 3.18 | 19.89 | 172 | variability (inconsistent depths: χ²/dof 6.8; odd/even transits offset by -62.0 min (8.8σ): an eccentric eclipsing binary at 8.9579 d?; secondary eclipse at phase 0.508, 85% of the transit's depth (SNR 17.4): a companion that bright is a star (eclipsing binary)) |
| 11.19828 d | 175 | 4.32 | 19.26 | 67 | threshold (inconsistent depths: χ²/dof 4.9; secondary eclipse at phase 0.404, 74% of the transit's depth (SNR 15.6): a companion that bright is a star (eclipsing binary)) |
| 13.43745 d | 160.2 | 4.59 | 18.21 | 60 | threshold (inconsistent depths: χ²/dof 2.7; odd/even transits offset by -101.8 min (14.5σ): an eccentric eclipsing binary at 26.8749 d?; secondary eclipse at phase 0.827, 80% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |
| 8.957421 d | 144.1 | 4.01 | 17.76 | 89 | alias (inconsistent depths: χ²/dof 2.7; odd/even depths differ by 3.1σ; odd/even transits offset by 105.1 min (13.2σ): an eccentric eclipsing binary at 17.9148 d?; secondary eclipse at phase 0.742, 85% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

