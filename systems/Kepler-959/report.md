# Kepler-959

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137411481 | 9 | 30 min, 10 min, 2 min | 89,014 | 2458683 to 2460559 |
| Kepler | kplr005621125 | 19 | 29 min, 59 s | 164,211 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 4.019 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-959 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 15.3) | — | 0.02078 +0.00074 −0.00079 | 88.72 +0.59 −0.43 | 0.405 +0.113 −0.175 | 18.16 +0.90 −1.00 | 5.836 +0.198 −0.178 | 432 +31 −32 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455691.06000 ± 0.00425, P 14.8006667 ± 0.000148 d, 425 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 10190 m/s, mass < 187.3 M Jup (95%), e held.

![Kepler-959 b folded, Kepler](figures/Kepler-959_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-959 b subtracted; 88,563 points over 1875.84 d, white noise 2271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.66315 d | 279600 | 0.476 | 150.5 | 0 | residue (0 transits with data) |
| 67.04581 d | 118300 | 0.476 | 98.23 | 0 | residue (0 transits with data) |
| 74.22055 d | 92810 | 0.476 | 88.24 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 102.5σ; another planet's transit or a gap's edge?)) |
| 80.68073 d | 92280 | 0.476 | 88.01 | 1 | residue (1 transit with data; odd/even depths differ by 124.7σ (283802 and 3223 ppm): an eclipsing binary at 161.3615 d?) |
| 78.76537 d | 91440 | 0.476 | 87.32 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 102.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 124.5σ; odd/even depths differ by 125.0σ (283256 and 2164 ppm): an eclipsing binary at 157.5307 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-959 b subtracted; 163,527 points over 1470.42 d, white noise 101.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9809258 d | 181 | 10.9 | 32.49 | 1301 | threshold |
| 1.961909 d | 189.2 | 10 | 22.98 | 653 | alias (secondary eclipse at phase 0.460, 90% of the transit's depth (SNR 20.6): a companion that bright is a star (eclipsing binary)) |
| 2.942824 d | 188.4 | 10.4 | 19.01 | 433 | alias (secondary eclipse at phase 0.661, 99% of the transit's depth (SNR 18.8): a companion that bright is a star (eclipsing binary)) |
| 3.923927 d | 188.8 | 9.81 | 16.16 | 328 | alias (secondary eclipse at phase 0.503, 103% of the transit's depth (SNR 16.4): a companion that bright is a star (eclipsing binary)) |
| 4.904892 d | 193.5 | 10.2 | 15.04 | 258 | threshold (secondary eclipse at phase 0.794, 94% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-959 b subtracted; 252,134 points over 5605.67 d, white noise 104.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.980881 d | 237 | 5.44 | 38.55 | 1526 | variability |
| 1.961928 d | 217 | 6.72 | 26.65 | 765 | variability (secondary eclipse at phase 0.499, 100% of the transit's depth (SNR 26.6): a companion that bright is a star (eclipsing binary)) |
| 2.943018 d | 214.2 | 7.65 | 22.27 | 511 | alias (secondary eclipse at phase 0.668, 99% of the transit's depth (SNR 21.9): a companion that bright is a star (eclipsing binary)) |
| 3.924004 d | 203.7 | 8.41 | 19.18 | 386 | threshold (secondary eclipse at phase 0.253, 101% of the transit's depth (SNR 19.2): a companion that bright is a star (eclipsing binary)) |
| 4.904905 d | 203.6 | 9.05 | 17.74 | 309 | threshold (secondary eclipse at phase 0.602, 98% of the transit's depth (SNR 17.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

