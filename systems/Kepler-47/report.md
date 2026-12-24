# Kepler-47

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271548206 | 10 | 2 min | 176,776 | 2458683 to 2460559 |
| Kepler | kplr010020423 | 23 | 29 min, 59 s | 453,203 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 37.44 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 12.36 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 8.411 mmag (an upper bound).

## Kepler-47 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-47 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.01) | — | — | — | — | — | — | — | not run |
| Kepler | 4 | folded (SNR 18.2) | — | — | — | — | — | — | — | not constrained (the likelihood is flat), 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 4 transits folded at one period: T0 2455550.46594 ± 0.00417, P 302.7687663 ± 0.003 d, 3060 ppm in the fold.

Kepler fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-47 c folded, Kepler](figures/Kepler-47_c_kepler_fold.svg)

## Kepler-47 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | not recovered (fold SNR 7.88) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.88; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-47 b, Kepler-47 c, Kepler-47 d subtracted; 176,114 points over 1875.85 d, white noise 30490 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 25.2. Listed: 7.448404 d (162400 ppm, SNR 229.5, 33 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.448404 d | 162400 | 3.37 | 229.5 | 33 | threshold (inconsistent depths: χ²/dof 8.2; secondary eclipse at phase 0.487, 11030 ppm (SNR 16.3): the planet's dayside, or an eclipsing binary) |
| 14.89667 d | 164800 | 3.34 | 168.1 | 17 | alias (inconsistent depths: χ²/dof 8.9; secondary eclipse at phase 0.500, 97% of the transit's depth (SNR 154.6): a companion that bright is a star (eclipsing binary)) |
| 3.7242 d | 79270 | 3.16 | 157.6 | 70 | alias (inconsistent depths: χ²/dof 397.7; odd/even depths differ by 164.7σ; odd/even depths differ by 155.8σ (167970 and 10556 ppm): an eclipsing binary at 7.4484 d?; odd/even transits offset by 118.3 min (43.5σ): an eccentric eclipsing binary at 7.4484 d?) |
| 22.34504 d | 165100 | 3.24 | 144.1 | 12 | alias (inconsistent depths: χ²/dof 16.9; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (169112 and 161439 ppm): an eclipsing binary at 44.6901 d?; secondary eclipse at phase 0.333, 99% of the transit's depth (SNR 127.1): a companion that bright is a star (eclipsing binary)) |
| 2.482791 d | 52730 | 3.38 | 130.6 | 102 | alias (inconsistent depths: χ²/dof 358.0; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (50303 and 55111 ppm): an eclipsing binary at 4.9656 d?; secondary eclipse at phase 0.464, 3688 ppm (SNR 9.0): the planet's dayside, or an eclipsing binary) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-47 b, Kepler-47 c, Kepler-47 d subtracted; 450,922 points over 1459.46 d, white noise 511.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 50. Listed: 7.448394 d (148200 ppm, SNR 3674, 40 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.448394 d | 148200 | 2.36 | 3674 | 40 | threshold (inconsistent depths: χ²/dof 299.6; odd/even depths differ by 14.1σ; secondary eclipse at phase 0.486, 5457 ppm (SNR 219.7): the planet's dayside, or an eclipsing binary) |
| 14.89683 d | 152000 | 2.31 | 2620 | 20 | alias (inconsistent depths: χ²/dof 89.7; odd/even depths differ by 28.6σ (150416 and 153739 ppm): an eclipsing binary at 29.7937 d?; secondary eclipse at phase 0.500, 97% of the transit's depth (SNR 2555.1): a companion that bright is a star (eclipsing binary)) |
| 22.34528 d | 152400 | 2.27 | 2206 | 14 | alias (inconsistent depths: χ²/dof 84.0; odd/even depths differ by 20.5σ (154747 and 151880 ppm): an eclipsing binary at 44.6906 d?; secondary eclipse at phase 0.333, 100% of the transit's depth (SNR 2190.8): a companion that bright is a star (eclipsing binary)) |
| 3.724316 d | 34310 | 3.43 | 1904 | 210 | alias (inconsistent depths: χ²/dof 47608.5; odd/even depths differ by 3148.3σ; odd/even depths differ by 2552.7σ (103255 and 4671 ppm): an eclipsing binary at 7.4486 d?) |
| 29.79359 d | 138300 | 2.49 | 1832 | 10 | alias (inconsistent depths: χ²/dof 95.9; odd/even depths differ by 7.8σ; odd/even depths differ by 22.8σ (141650 and 138201 ppm): an eclipsing binary at 59.5872 d?; secondary eclipse at phase 0.751, 81% of the transit's depth (SNR 1612.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-47 b, Kepler-47 c, Kepler-47 d subtracted; 627,036 points over 5594.69 d, white noise 605.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 60.8. Listed: 7.448408 d (155100 ppm, SNR 3997, 73 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.448408 d | 155100 | 2.25 | 3997 | 73 | threshold (inconsistent depths: χ²/dof 230.1; odd/even depths differ by 16.6σ; odd/even depths differ by 9.7σ (155473 and 154716 ppm): an eclipsing binary at 14.8968 d?; secondary eclipse at phase 0.488, 5601 ppm (SNR 239.3): the planet's dayside, or an eclipsing binary) |
| 14.89679 d | 152200 | 2.31 | 2829 | 37 | alias (inconsistent depths: χ²/dof 348.5; odd/even depths differ by 20.1σ; odd/even depths differ by 33.7σ (150755 and 154395 ppm): an eclipsing binary at 29.7936 d?; secondary eclipse at phase 0.500, 93% of the transit's depth (SNR 2718.2): a companion that bright is a star (eclipsing binary)) |
| 22.3451 d | 145000 | 2.43 | 2372 | 26 | alias (inconsistent depths: χ²/dof 572.8; odd/even depths differ by 22.8σ; odd/even depths differ by 7.8σ (145127 and 146080 ppm): an eclipsing binary at 44.6902 d?; secondary eclipse at phase 0.666, 95% of the transit's depth (SNR 2307.2): a companion that bright is a star (eclipsing binary)) |
| 3.724349 d | 34230 | 3.43 | 2155 | 280 | alias (inconsistent depths: χ²/dof 45909.1; odd/even depths differ by 3559.3σ; odd/even depths differ by 2862.4σ (101845 and 4526 ppm): an eclipsing binary at 7.4487 d?) |
| 29.7935 d | 151300 | 2.3 | 2039 | 19 | alias (inconsistent depths: χ²/dof 62.5; odd/even depths differ by 8.8σ; odd/even depths differ by 11.2σ (152683 and 151011 ppm): an eclipsing binary at 59.5870 d?; secondary eclipse at phase 0.750, 99% of the transit's depth (SNR 2051.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

