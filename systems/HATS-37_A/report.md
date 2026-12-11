# HATS-37 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 6036597 | 3 | 30 min, 10 min, 3 min | 14,633 | 2458571 to 2460067 |

## HATS-37 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 25.9) | — | 0.06024 +0.00143 −0.00143 | 89.25 +0.47 −0.50 | 0.157 +0.104 −0.099 | 12.03 +0.19 −0.19 | 2.875 +0.050 −0.045 | 3629 +175 −170 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 19 transits folded at one period: T0 2459319.26652 ± 0.00247, P 4.3319651 ± 0.0000247 d, 3990 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HATS-37 A b folded, TESS](figures/HATS-37_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-37 A b subtracted; 14,432 points over 1495.72 d, white noise 13950 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 22.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.42792 d | 664900 | 3.18 | 54.3 | 2 | untested (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 9.6σ (560120 and 798508 ppm): an eclipsing binary at 94.8558 d?) |
| 45.9458 d | 664900 | 3.18 | 54.3 | 2 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?)) |
| 44.5535 d | 664900 | 3.18 | 54.3 | 2 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 9.6σ (560120 and 798508 ppm): an eclipsing binary at 89.1070 d?) |
| 43.24311 d | 664900 | 3.18 | 54.3 | 2 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?)) |
| 42.00759 d | 664900 | 3.18 | 54.3 | 2 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 9.6σ (560120 and 798508 ppm): an eclipsing binary at 84.0152 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

