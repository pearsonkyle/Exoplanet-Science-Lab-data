# LHS 1478

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 396562848 | 10 | 2 min | 153,634 | 2458791 to 2460663 |

## LHS 1478 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 108 | folded (SNR 36.8) | — | 0.04396 +0.00068 −0.00070 | 87.63 +0.16 −0.18 | 0.683 +0.029 −0.027 | 16.51 +0.53 −0.55 | 0.712 +0.010 −0.009 | 1932 +61 −61 | ok, 108 windows |

TESS: too shallow to time transit by transit; all 138 transits folded at one period: T0 2459726.43216 ± 0.000604, P 1.9495389 ± 0.00000218 d, 1940 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (57 velocities: CARMENES VIS, 57; left out as too coarse for this planet: Gaia RVS): K 3.16 +0.59 −0.55 m/s, mass 0.0072 +0.0014 −0.0013 M Jup (2.3 M⊕), e 0.112 +0.126 −0.080 (consistent with zero: under 0.296 at 95%). The catalogue: K 3.12 m/s, 0.00714222 M Jup, e 0.038.

![LHS 1478 b folded, TESS](figures/LHS_1478_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LHS 1478 b subtracted; 152,947 points over 1872.13 d, white noise 1975 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.16859 d | 1815 | 1.74 | 9.037 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 16, 4.5σ; another planet's transit or a gap's edge?)) |
| 65.72996 d | 2294 | 1.61 | 8.91 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, -3.0σ; another planet's transit or a gap's edge?)) |
| 75.05786 d | 2348 | 1.48 | 8.882 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 20, 3.2σ; another planet's transit or a gap's edge?)) |
| 82.16421 d | 1830 | 0.89 | 8.86 | 5 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 18, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ) |
| 83.78542 d | 1919 | 1.74 | 8.831 | 3 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 18, 4.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

