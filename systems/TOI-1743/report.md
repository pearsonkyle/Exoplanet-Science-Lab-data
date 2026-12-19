# TOI-1743

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219860288 | 40 | 2 min, 10 min | 591,334 | 2458711 to 2460663 |

## TOI-1743 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 196 | folded (SNR 26.8) | — | 0.04672 +0.00118 −0.00129 | 87.95 +0.15 −0.14 | 0.828 +0.019 −0.024 | 23.08 +1.15 −1.04 | 0.906 +0.019 −0.020 | 2183 +111 −119 | ok, not converged, 196 windows |

TESS: too shallow to time transit by transit; all 257 transits folded at one period: T0 2459686.08950 ± 0.000727, P 4.2660473 ± 0.00000551 d, 1860 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 6604 m/s, mass < 27.84 M Jup (95%), e held.

![TOI-1743 b folded, TESS](figures/TOI-1743_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1743 b subtracted; 588,696 points over 1951.42 d, white noise 4104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.22909 d | 1055 | 3.16 | 6.26 | 9 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 7, 7.4σ; another planet's transit or a gap's edge?)) |
| 99.05594 d | 1048 | 2.36 | 5.731 | 10 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 7, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (2008 and 425 ppm): an eclipsing binary at 198.1119 d?) |
| 67.28363 d | 1331 | 1.41 | 5.67 | 11 | candidate |
| 30.49802 d | 903.1 | 1.17 | 5.543 | 25 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 23, 7.8σ; another planet's transit or a gap's edge?)) |
| 44.77185 d | 986.2 | 1.04 | 5.248 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

