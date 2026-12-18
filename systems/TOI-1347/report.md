# TOI-1347

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229747848 | 39 | 2 min | 622,232 | 2458683 to 2460663 |

## TOI-1347 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1028 | folded (SNR 32.6) | — | 0.02134 +0.00070 −0.00066 | 79.23 +0.57 −0.57 | 0.826 +0.017 −0.019 | 4.42 +0.15 −0.15 | 0.897 +0.026 −0.023 | 455 +30 −28 | ok, not converged, 342 windows |

TESS: too shallow to time transit by transit; all 1217 transits folded at one period: T0 2459673.35041 ± 0.00078, P 0.8474246 ± 0.00000116 d, 383 ppm in the fold.

TESS fit: 342 of 1026 windows fitted (one in 3), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.274 +0.242 −0.202 g/cm³, every a/R★ from it): Rp/R★ 0.02071 +0.00209 −0.00164, i 78.77 +0.77 −0.73°, b 0.860 +0.043 −0.046, a/R★ 4.42 +0.15 −0.14.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 697.4 m/s, mass < 3.137 M Jup (95%), e held. The catalogue: K 7.74 m/s, 0.03492451 M Jup, e 0.

![TOI-1347 b folded, TESS](figures/TOI-1347_b_tess_fold.svg)

## TOI-1347 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 173 | folded (SNR 13.7) | — | 0.01727 +0.00070 −0.00069 | 87.79 +0.39 −0.31 | 0.545 +0.064 −0.083 | 14.14 +0.50 −0.48 | 2.257 +0.083 −0.091 | 298 +25 −23 | ok, not converged, 171 windows |

TESS: too shallow to time transit by transit; all 222 transits folded at one period: T0 2459671.10957 ± 0.00179, P 4.8419656 ± 0.0000152 d, 275 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.274 +0.242 −0.202 g/cm³, every a/R★ from it): Rp/R★ 0.01905 +0.00158 −0.00145, i 88.04 +1.00 −0.56°, b 0.483 +0.131 −0.241, a/R★ 14.13 +0.49 −0.43.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 475.6 m/s, mass < 3.793 M Jup (95%), e held. The catalogue: K 2.59 m/s, 0.02013665 M Jup, e 0.

![TOI-1347 c folded, TESS](figures/TOI-1347_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1347 b, TOI-1347 c subtracted; 619,644 points over 1979.43 d, white noise 1475 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.09625 d | 489.9 | 5.76 | 9.446 | 9 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 19.5) |
| 81.39483 d | 644 | 3.04 | 9.289 | 11 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 3, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 3.9σ (1007 and 460 ppm): an eclipsing binary at 162.7897 d?; odd/even transits offset by 50.9 min (3.7σ): an eccentric eclipsing binary at 162.7897 d?) |
| 43.01458 d | 367.1 | 3.49 | 8.079 | 21 | candidate (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 12.7) |
| 89.93451 d | 687.8 | 2.24 | 7.468 | 8 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 13.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (1087 and 309 ppm): an eclipsing binary at 179.8690 d?) |
| 41.57857 d | 288.3 | 5.02 | 7.457 | 19 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 10.3; odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (91 and 531 ppm): an eclipsing binary at 83.1571 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

