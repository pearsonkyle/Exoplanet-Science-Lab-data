# TOI-1438

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229650439 | 38 | 2 min | 589,276 | 2458683 to 2460663 |

## TOI-1438 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 165 | folded (SNR 32.5) | — | 0.03325 +0.00249 −0.00064 | 86.28 +0.12 −0.15 | 0.956 +0.004 −0.007 | 14.73 +0.43 −0.48 | 1.056 +0.036 −0.024 | 1105 +172 −42 | ok, not converged, 164 windows |

TESS: too shallow to time transit by transit; all 204 transits folded at one period: T0 2459675.58253 ± 0.00074, P 5.1396719 ± 0.00000666 d, 734 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.292 +0.223 −0.198 g/cm³, every a/R★ from it): Rp/R★ 0.03324 +0.00235 −0.00181, i 86.29 +0.13 −0.13°, b 0.954 +0.007 −0.007, a/R★ 14.74 +0.46 −0.44.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 506.6 m/s, mass < 3.935 M Jup (95%), e held. The catalogue: K 3.8 m/s, 0.02957571 M Jup, e 0.

![TOI-1438 b folded, TESS](figures/TOI-1438_b_tess_fold.svg)

## TOI-1438 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 84 | folded (SNR 29.6) | — | 0.03019 +0.00090 −0.00092 | 87.67 +0.10 −0.10 | 0.901 +0.008 −0.010 | 22.13 +0.79 −0.78 | 1.629 +0.043 −0.038 | 911 +55 −55 | ok, 84 windows |

TESS: too shallow to time transit by transit; all 115 transits folded at one period: T0 2459670.43594 ± 0.00124, P 9.4280786 ± 0.0000205 d, 717 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.292 +0.223 −0.198 g/cm³, every a/R★ from it): Rp/R★ 0.02987 +0.00138 −0.00136, i 87.66 +0.10 −0.09°, b 0.902 +0.011 −0.017, a/R★ 22.08 +0.69 −0.66.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 590.1 m/s, mass < 5.613 M Jup (95%), e held. The catalogue: K 3.5 m/s, 0.03335133 M Jup, e 0.

![TOI-1438 c folded, TESS](figures/TOI-1438_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1438 b, TOI-1438 c subtracted; 586,655 points over 1979.43 d, white noise 1210 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.78299 d | 982.3 | 5.48 | 24.17 | 9 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 57.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.3σ; odd/even depths differ by 18.2σ (207 and 1679 ppm): an eclipsing binary at 179.5660 d?) |
| 87.95256 d | 1030 | 5.01 | 23.67 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 57.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.4σ; odd/even depths differ by 27.5σ (66 and 2490 ppm): an eclipsing binary at 175.9051 d?) |
| 74.66081 d | 999.7 | 4.37 | 22.91 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 22, 57.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.8σ; odd/even depths differ by 11.1σ (174 and 1298 ppm): an eclipsing binary at 149.3216 d?) |
| 94.84187 d | 899.5 | 4.73 | 21.64 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 58.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.8σ; odd/even depths differ by 16.3σ (1441 and 45 ppm): an eclipsing binary at 189.6837 d?) |
| 99.63126 d | 821.5 | 5.68 | 21.45 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 58.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.6σ; odd/even depths differ by 27.5σ (44 and 2251 ppm): an eclipsing binary at 199.2625 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

