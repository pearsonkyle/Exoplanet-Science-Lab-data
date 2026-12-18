# TOI-1452

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 420112589 | 40 | 2 min | 617,920 | 2458683 to 2460663 |

## TOI-1452 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 76 | folded (SNR 28.4) | — | 0.05485 +0.00110 −0.00123 | 89.51 +0.14 −0.11 | 0.412 +0.076 −0.104 | 48.15 +1.66 −1.75 | 1.705 +0.031 −0.029 | 3008 +122 −134 | ok, 76 windows |

TESS: too shallow to time transit by transit; all 104 transits folded at one period: T0 2459676.04809 ± 0.00142, P 11.0619466 ± 0.0000276 d, 2970 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (21 velocities: CARMENES VIS, 21; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 12.86 m/s, mass < 0.03938 M Jup (95%), e 0.228 +0.479 −0.173 (consistent with zero: under 0.827 at 95%). The catalogue: K 3.5 m/s, 0.01516542 M Jup, e 0.

![TOI-1452 b folded, TESS](figures/TOI-1452_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1452 b subtracted; 615,232 points over 1979.43 d, white noise 5138 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9341526 d | 187.2 | 4.96 | 11.45 | 951 | threshold (inconsistent depths: χ²/dof 1.3) |
| 2.802405 d | 196.6 | 7.79 | 9.012 | 317 | alias |
| 1.868309 d | 174.6 | 6.25 | 8.621 | 476 | alias (secondary eclipse at phase 0.488, 98% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 3.735135 d | 289.6 | 3.68 | 7.466 | 235 | threshold |
| 4.668819 d | 401.4 | 1.92 | 6.566 | 187 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

