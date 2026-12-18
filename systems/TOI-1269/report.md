# TOI-1269

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198241702 | 43 | 2 min, 3 min | 641,408 | 2458683 to 2460663 |

## TOI-1269 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 216 | folded (SNR 43.6) | — | 0.02640 +0.00050 −0.00053 | 89.22 +0.53 −0.63 | 0.171 +0.133 −0.115 | 12.39 +0.28 −0.28 | 2.639 +0.053 −0.056 | 697 +27 −28 | ok, 108 windows |

TESS: too shallow to time transit by transit; all 275 transits folded at one period: T0 2459673.30080 ± 0.00228, P 4.2529971 ± 0.0000169 d, 655 ppm in the fold.

TESS fit: 108 of 216 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.895 +0.158 −0.137 g/cm³, every a/R★ from it): Rp/R★ 0.02714 +0.00084 −0.00085, i 89.34 +0.46 −0.59°, b 0.140 +0.124 −0.098, a/R★ 12.19 +0.33 −0.30.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 928.1 m/s, mass < 6.947 M Jup (95%), e held. The catalogue: K 2.7 m/s, 0.02013665 M Jup, e 0.

![TOI-1269 b folded, TESS](figures/TOI-1269_b_tess_fold.svg)

## TOI-1269 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 98 | folded (SNR 24.8) | — | 0.02445 +0.00049 −0.00050 | 88.33 +0.14 −0.14 | 0.611 +0.032 −0.037 | 21.00 +0.67 −0.63 | 2.764 +0.031 −0.031 | 598 +24 −24 | ok, not converged, 97 windows |

TESS: too shallow to time transit by transit; all 129 transits folded at one period: T0 2459674.43060 ± 0.00238, P 9.2378701 ± 0.0000385 d, 534 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 1.895 +0.158 −0.137 g/cm³, every a/R★ from it): Rp/R★ 0.02387 +0.00095 −0.00103, i 88.27 +0.19 −0.15°, b 0.617 +0.046 −0.056, a/R★ 20.45 +0.55 −0.50.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 656.6 m/s, mass < 6.466 M Jup (95%), e held.

![TOI-1269 c folded, TESS](figures/TOI-1269_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1269 b, TOI-1269 c subtracted; 638,491 points over 1979.43 d, white noise 1675 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.59629 d | 1065 | 0.712 | 7.62 | 9 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 18, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (688 and 1576 ppm): an eclipsing binary at 199.1926 d?) |
| 84.31523 d | 950 | 0.612 | 6.871 | 11 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 22, 10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 3.3σ (619 and 1524 ppm): an eclipsing binary at 168.6305 d?) |
| 79.53293 d | 984.4 | 0.494 | 6.744 | 12 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 23, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.2σ (1451 and 486 ppm): an eclipsing binary at 159.0659 d?) |
| 71.60145 d | 1064 | 0.447 | 6.73 | 11 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 25, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (1790 and 514 ppm): an eclipsing binary at 143.2029 d?) |
| 50.30214 d | 324.7 | 1.82 | 5.677 | 21 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 36, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

