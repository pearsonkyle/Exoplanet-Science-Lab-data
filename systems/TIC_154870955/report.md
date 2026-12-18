# TIC 154870955

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 154870955 | 13 | 30 min, 10 min, 3 min | 71,190 | 2458816 to 2460663 |

## TIC 154870955 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | folded (SNR 10.2) | — | 0.03476 +0.00216 −0.00231 | 88.52 +0.42 −0.29 | 0.579 +0.084 −0.151 | 22.15 +1.20 −1.08 | 2.359 +0.178 −0.134 | 1209 +155 −155 | ok, 34 windows |

TESS: too shallow to time transit by transit; all 51 transits folded at one period: T0 2459739.64649 ± 0.00227, P 7.9698676 ± 0.0000339 d, 1200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 3948 m/s, mass < 36.75 M Jup (95%), e held.

![TIC 154870955 b folded, TESS](figures/TIC_154870955_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 154870955 b subtracted; 70,777 points over 1846.67 d, white noise 1995 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.1452 d | 10270 | 2.06 | 19.02 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 23, 15.3σ; another planet's transit or a gap's edge?)) |
| 93.87553 d | 7976 | 2.06 | 17.52 | 3 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 19, 17.7σ; another planet's transit or a gap's edge?)) |
| 81.90148 d | 9959 | 1.47 | 17.08 | 4 | threshold (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 123.4; odd/even depths differ by 5.2σ; odd/even depths differ by 6.5σ (1725 and 11470 ppm): an eclipsing binary at 163.8030 d?) |
| 85.38375 d | 7594 | 2.06 | 16.7 | 3 | threshold (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 218.6; odd/even depths differ by 15.3σ; odd/even depths differ by 15.6σ (14834 and 848 ppm): an eclipsing binary at 170.7675 d?) |
| 80.03738 d | 11130 | 1.44 | 16.37 | 3 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 23, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (13466 and 4474 ppm): an eclipsing binary at 160.0748 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

