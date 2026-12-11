# HATS-54

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363851359 | 5 | 30 min, 2 min | 66,894 | 2458597 to 2461151 |

## HATS-54 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | folded (SNR 33.3) | — | 0.08491 +0.00156 −0.00170 | 83.57 +0.33 −0.30 | 0.725 +0.020 −0.025 | 6.47 +0.14 −0.14 | 2.449 +0.046 −0.044 | 7209 +267 −287 | ok, 45 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459873.86749 ± 0.00193, P 2.5441749 ± 0.00000665 d, 6430 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HATS-54 b folded, TESS](figures/HATS-54_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-54 b subtracted; 66,621 points over 2554.3 d, white noise 8207 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 9.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.1451 d | 27510 | 1.48 | 22.46 | 2 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.7σ (30878 and 21731 ppm): an eclipsing binary at 84.2902 d?) |
| 70.21703 d | 22500 | 1.75 | 20.68 | 2 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.998, 37% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 63.83366 d | 22500 | 1.75 | 20.68 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (28303 and 15070 ppm): an eclipsing binary at 127.6673 d?) |
| 47.71287 d | 25520 | 1.48 | 20.54 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.7σ (30841 and 16350 ppm): an eclipsing binary at 95.4257 d?) |
| 72.03306 d | 30870 | 1.48 | 20.04 | 2 | untested (single event: one transit carries 97% of the SNR²; odd/even depths differ by 7.2σ (30837 and 10565 ppm): an eclipsing binary at 144.0661 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

