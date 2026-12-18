# TIC 139702105

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139702105 | 3 | 2 min, 10 min, 3 min | 44,878 | 2458438 to 2461046 |

## TIC 139702105 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 12.6) | — | 0.01995 +0.00103 −0.00098 | 86.19 +0.27 −0.30 | 0.858 +0.021 −0.022 | 12.89 +0.71 −0.67 | 2.232 +0.101 −0.093 | 398 +42 −38 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 18 transits folded at one period: T0 2459744.01257 ± 0.00175, P 6.8360038 ± 0.0000159 d, 351 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (18 velocities: Gaia RVS, 18): the sets are too coarse for this planet: K < 272.6 m/s, mass < 2.453 M Jup (95%), e held.

![TIC 139702105 b folded, TESS](figures/TIC_139702105_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 139702105 b subtracted; 44,585 points over 2607.73 d, white noise 618.7 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 8.13. Listed: 29.51075 d (4142 ppm, SNR 31.49, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.51075 d | 4142 | 0.992 | 31.49 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 87, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.0σ; odd/even depths differ by 25.0σ (7672 and 1054 ppm): an eclipsing binary at 59.0215 d?) |
| 62.63371 d | 3575 | 0.961 | 28.54 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 41, 21.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.1σ; odd/even depths differ by 28.2σ (7722 and 530 ppm): an eclipsing binary at 125.2674 d?) |
| 57.06627 d | 3574 | 0.961 | 28.53 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 45, 21.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.1σ; odd/even depths differ by 28.2σ (7723 and 530 ppm): an eclipsing binary at 114.1325 d?) |
| 67.57836 d | 3607 | 0.961 | 28.53 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 38, 21.1σ; another planet's transit or a gap's edge?)) |
| 64.19944 d | 3607 | 0.961 | 28.53 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 40, 21.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

