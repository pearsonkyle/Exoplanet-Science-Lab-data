# Kepler-560

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239275865 | 7 | 2 min | 126,874 | 2459420 to 2460559 |
| Kepler | kplr008845205 | 20 | 29 min, 59 s | 312,438 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 58.79 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 16.13 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 6.689 mmag (an upper bound).

## Kepler-560 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 63 | 3.78 | 0.05189 +0.00064 −0.00059 | 89.07 +0.05 −0.06 | 0.798 +0.019 −0.020 | 49.35 +1.86 −1.87 | 1.962 +0.029 −0.028 | 2692 +67 −61 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 63 times over 3.9 yr; T0 2455775.851747 ± 0.000426, P 18.47763364 ± 1.8e-5 d; χ²ᵣ 2.136, scatter 5.569 min (median error 3.78 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1767 ± 3390 ms/yr (ΔBIC 3.563).

![O − C of Kepler-560 b](figures/Kepler-560_b_oc.svg)

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 21480 m/s, mass < 173.3 M Jup (95%), e held.

![Kepler-560 b folded, Kepler](figures/Kepler-560_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-560 b subtracted; 126,357 points over 1139.22 d, white noise 35910 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.72. Listed: 5.403475 d (25590 ppm, SNR 20.99, 33 transits); 69.34531 d (47380 ppm, SNR 14.07, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.403475 d | 25590 | 2.56 | 20.99 | 33 | threshold (inconsistent depths: χ²/dof 14.2; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (30174 and 20999 ppm): an eclipsing binary at 10.8069 d?; secondary eclipse at phase 0.497, 58% of the transit's depth (SNR 12.0): a companion that bright is a star (eclipsing binary)) |
| 2.701732 d | 20540 | 2.03 | 20.75 | 67 | alias (inconsistent depths: χ²/dof 7.9; odd/even depths differ by 5.2σ; odd/even depths differ by 5.3σ (25935 and 15440 ppm): an eclipsing binary at 5.4035 d?; odd/even transits offset by 34.9 min (3.2σ): an eccentric eclipsing binary at 5.4035 d?) |
| 10.80708 d | 29350 | 3.23 | 19.82 | 17 | alias (inconsistent depths: χ²/dof 20.4; secondary eclipse at phase 0.500, 67% of the transit's depth (SNR 12.8): a companion that bright is a star (eclipsing binary)) |
| 16.21028 d | 27470 | 3.69 | 16.74 | 12 | alias (inconsistent depths: χ²/dof 21.6; secondary eclipse at phase 0.334, 81% of the transit's depth (SNR 12.9): a companion that bright is a star (eclipsing binary)) |
| 21.61458 d | 27920 | 4.07 | 16.4 | 10 | alias (inconsistent depths: χ²/dof 26.1; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (34491 and 23955 ppm): an eclipsing binary at 43.2292 d?; secondary eclipse at phase 0.751, 79% of the transit's depth (SNR 12.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-560 b subtracted; 311,697 points over 1459.45 d, white noise 399.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.15332 d | 311.2 | 1.57 | 7.441 | 34 | candidate |
| 23.55755 d | 196 | 2.68 | 7.407 | 50 | threshold (one transit deviates (epoch 18, 4.3σ; another planet's transit or a gap's edge?)) |
| 72.31082 d | 347.3 | 3.3 | 7.301 | 13 | candidate (one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (156 and 492 ppm): an eclipsing binary at 144.6216 d?) |
| 6.539819 d | 223.9 | 0.474 | 7.047 | 29 | candidate (one transit deviates (epoch 197, -3.4σ; another planet's transit or a gap's edge?)) |
| 13.87761 d | 341 | 0.404 | 6.934 | 14 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-560 b subtracted; 438,148 points over 5594.7 d, white noise 425 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.38813 d | 343.2 | 2.54 | 6.419 | 17 | alias |
| 21.61295 d | 112.9 | 3.47 | 5.228 | 68 | alias (one transit deviates (epoch 206, 6.1σ; another planet's transit or a gap's edge?)) |
| 16.21335 d | 152.1 | 1.34 | 4.913 | 71 | alias |
| 33.45491 d | 202.1 | 1.53 | 4.794 | 41 | candidate |
| 27.02501 d | 252.6 | 0.701 | 4.672 | 14 | alias (inconsistent depths: χ²/dof 4.7; odd/even depths differ by 3.3σ) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

