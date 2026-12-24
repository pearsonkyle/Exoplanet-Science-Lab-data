# Kepler-1229

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273373582 | 6 | 2 min, 3 min | 91,226 | 2459420 to 2460559 |
| Kepler | kplr010027247 | 16 | 29 min, 59 s | 274,156 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 31.57 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 12.39 mmag (an upper bound). ZTF r: no period in 18 seasons, rms beyond its errors 6.722 mmag (an upper bound).

## Kepler-1229 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | folded (SNR 9.01) | — | 0.02112 +0.00116 −0.00125 | 89.87 +0.08 −0.09 | 0.302 +0.179 −0.192 | 131.86 +6.83 −6.67 | 4.837 +0.249 −0.238 | 446 +50 −51 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455716.90490 ± 0.00555, P 86.8312128 ± 0.00117 d, 441 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1229 b folded, Kepler](figures/Kepler-1229_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1229 b subtracted; 90,831 points over 1139.21 d, white noise 34710 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.26. Listed: 0.8100883 d (4714 ppm, SNR 12.45, 184 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8100883 d | 4714 | 1.81 | 12.45 | 184 | threshold (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.512, 76% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 0.6075612 d | 3760 | 1.65 | 11.13 | 248 | threshold (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.358, 91% of the transit's depth (SNR 10.0): a companion that bright is a star (eclipsing binary)) |
| 1.215122 d | 4332 | 2.07 | 9.939 | 123 | threshold (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.319, 83% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 1.620161 d | 5087 | 1.94 | 9.932 | 94 | alias (inconsistent depths: χ²/dof 2.3; secondary eclipse at phase 0.755, 80% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 1.012591 d | 3724 | 1.95 | 9.107 | 148 | threshold (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.200, 91% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1229 b subtracted; 273,395 points over 1426.42 d, white noise 475.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5887401 d | 148.1 | 1.63 | 19.5 | 1586 | variability |
| 1.177447 d | 151.9 | 2.05 | 15.76 | 810 | variability (odd/even transits offset by 42.5 min (6.8σ): an eccentric eclipsing binary at 2.3549 d?; secondary eclipse at phase 0.495, 93% of the transit's depth (SNR 14.6): a companion that bright is a star (eclipsing binary)) |
| 1.766192 d | 150.5 | 2.34 | 13.78 | 540 | alias (secondary eclipse at phase 0.322, 96% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |
| 2.943567 d | 168.2 | 2.77 | 13.2 | 326 | threshold (secondary eclipse at phase 0.203, 85% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |
| 2.354915 d | 147.6 | 2.58 | 12.41 | 409 | alias (secondary eclipse at phase 0.494, 97% of the transit's depth (SNR 11.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1229 b subtracted; 364,226 points over 5594.7 d, white noise 487.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.588719 d | 148 | 1.63 | 19.59 | 1835 | variability (one transit deviates (epoch 9155, 4.7σ; another planet's transit or a gap's edge?)) |
| 1.177447 d | 151.7 | 2.05 | 15.81 | 941 | variability (odd/even transits offset by 43.5 min (6.5σ): an eccentric eclipsing binary at 2.3549 d?; secondary eclipse at phase 0.495, 93% of the transit's depth (SNR 14.7): a companion that bright is a star (eclipsing binary)) |
| 1.76618 d | 150.6 | 2.34 | 13.86 | 624 | alias (secondary eclipse at phase 0.322, 96% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |
| 2.94357 d | 169.6 | 2.77 | 13.38 | 376 | threshold (secondary eclipse at phase 0.203, 83% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |
| 2.354825 d | 149.8 | 2.58 | 12.55 | 468 | alias (secondary eclipse at phase 0.494, 92% of the transit's depth (SNR 11.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

