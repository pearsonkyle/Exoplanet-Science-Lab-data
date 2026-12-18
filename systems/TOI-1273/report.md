# TOI-1273

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 445859771 | 8 | 2 min, 30 min | 98,882 | 2458711 to 2460424 |

## TOI-1273 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 36 | 1.74 | 0.09447 +0.00806 −0.00562 | 84.71 +0.20 −0.23 | 0.956 +0.014 −0.013 | 10.96 +0.28 −0.32 | 1.639 +0.035 −0.024 | 8924 +1588 −1030 | ok, 36 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 36 times over 4.7 yr; T0 2459332.940246 ± 0.000222, P 4.63129454 ± 1.7e-6 d; χ²ᵣ 1.201, scatter 1.916 min (median error 1.74 min). No flag.

No period stands out in the O − C.

Period change (not significant): -249.9 ± 237 ms/yr (ΔBIC 2.248).

![O − C of TOI-1273 b](figures/TOI-1273_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 470.3 m/s, mass < 4.031 M Jup (95%), e held. The catalogue: K 26.7 m/s, 0.222 M Jup, e 0.055.

![TOI-1273 b folded, TESS](figures/TOI-1273_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1273 b subtracted; 98,432 points over 1712.15 d, white noise 1307 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.57119 d | 3114 | 1.64 | 13.81 | 2 | alias (single event: one transit carries 82% of the SNR²; odd/even depths differ by 3.6σ (3580 and 2054 ppm): an eclipsing binary at 127.1424 d?) |
| 82.04359 d | 2609 | 1.78 | 13.06 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 20, -3.2σ; another planet's transit or a gap's edge?)) |
| 59.07138 d | 2609 | 1.78 | 13.06 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 28, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (3392 and 1643 ppm): an eclipsing binary at 118.1428 d?) |
| 77.72551 d | 2608 | 1.78 | 13.05 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 21, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (1643 and 3392 ppm): an eclipsing binary at 155.4510 d?) |
| 47.63821 d | 2608 | 1.78 | 13.05 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 35, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (1643 and 3392 ppm): an eclipsing binary at 95.2764 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

