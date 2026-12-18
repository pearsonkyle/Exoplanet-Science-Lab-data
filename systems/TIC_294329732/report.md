# TIC 294329732

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 294329732 | 43 | 30 min, 10 min, 3 min | 272,880 | 2458325 to 2461046 |

## TIC 294329732 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 105 | folded (SNR 17.3) | — | 0.02146 +0.00065 −0.00068 | 88.59 +0.32 −0.28 | 0.530 +0.079 −0.108 | 21.44 +1.13 −1.04 | 3.033 +0.119 −0.100 | 460 +28 −29 | ok, 103 windows |

TESS: too shallow to time transit by transit; all 131 transits folded at one period: T0 2459687.37024 ± 0.00268, P 9.7565041 ± 0.0000333 d, 421 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 932.2 m/s, mass < 8.841 M Jup (95%), e held.

![TIC 294329732 b folded, TESS](figures/TIC_294329732_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 294329732 b subtracted; 271,305 points over 2720.51 d, white noise 872.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.02934 d | 4136 | 3.79 | 48.91 | 9 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 99.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 49.2σ; odd/even depths differ by 49.6σ (8383 and 101 ppm): an eclipsing binary at 176.0587 d?) |
| 65.75802 d | 2881 | 2.94 | 47.87 | 19 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 979.4; odd/even depths differ by 23.2σ; odd/even depths differ by 23.1σ (1518 and 4295 ppm): an eclipsing binary at 131.5160 d?) |
| 90.27047 d | 3608 | 3.05 | 47.13 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 117.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 45.4σ; odd/even depths differ by 45.5σ (7220 and 253 ppm): an eclipsing binary at 180.5409 d?) |
| 52.59648 d | 2373 | 3.59 | 45.76 | 20 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 925.4; odd/even depths differ by 24.9σ; odd/even depths differ by 24.7σ (1141 and 3702 ppm): an eclipsing binary at 105.1930 d?) |
| 92.13002 d | 3394 | 3.25 | 45.11 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 117.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.2σ; odd/even depths differ by 36.0σ (34 and 5457 ppm): an eclipsing binary at 184.2600 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

