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

**TESS:** TIC 139702105 b subtracted; 44,591 points over 2607.74 d, white noise 618.6 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 8.4. Listed: 29.51075 d (4142 ppm, SNR 32.55, 2 transits); 21.62453 d (1591 ppm, SNR 16.91, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.51075 d | 4142 | 0.992 | 32.55 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 87, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.9σ; odd/even depths differ by 25.8σ (7672 and 1054 ppm): an eclipsing binary at 59.0215 d?) |
| 67.64546 d | 3004 | 0.963 | 27.45 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 38, 25.0σ; another planet's transit or a gap's edge?)) |
| 64.26319 d | 3004 | 0.963 | 27.45 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 40, 25.0σ; another planet's transit or a gap's edge?)) |
| 58.42108 d | 3004 | 0.963 | 27.45 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 44, 25.0σ; another planet's transit or a gap's edge?)) |
| 62.69602 d | 3020 | 0.963 | 27.44 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 41, 25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.1σ; odd/even depths differ by 31.0σ (7718 and 553 ppm): an eclipsing binary at 125.3920 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
