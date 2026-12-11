# K2-350

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo212440430 | 2 | 29 min | 6,281 | 2457217 to 2458247 |

## K2-350 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 34 | folded (SNR 8.09) | — | 0.10957 +0.08651 −0.06986 | 82.75 +1.43 −3.41 | 1.315 +0.605 −0.279 | 10.33 +0.64 −0.49 | 0.000 +0.707 −0.000 | 12005 +26441 −10429 | ok, 24 windows |

K2: too shallow to time transit by transit; all 36 transits folded at one period: T0 2457731.44296 ± 0.00354, P 4.1638947 ± 0.0000496 d, 180 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-350 b folded, K2](figures/K2-350_b_k2_fold.svg)

## K2-350 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 7 | 5 | 14.4 | 0.02509 +0.00082 −0.00079 | 89.67 +0.23 −0.31 | 0.165 +0.147 −0.113 | 28.49 +1.13 −1.04 | 5.378 +0.213 −0.240 | 629 +42 −39 | ok, 5 windows |

**All missions on one line:** 5 times over 2.7 yr; T0 2457528.050457 ± 0.004130, P 19.99147110 ± 1.9e-4 d; χ²ᵣ 0.7389, scatter 18.72 min (median error 14.4 min). No flag.

![O − C of K2-350 c](figures/K2-350_c_oc.svg)

![K2-350 c folded, K2](figures/K2-350_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-350 b, K2-350 c subtracted; 6,080 points over 1029.02 d, white noise 166.8 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 9.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.82138 d | 2835 | 4.44 | 34.7 | 2 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 12, 3.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.006, 56% of the transit's depth (SNR 20.3): a companion that bright is a star (eclipsing binary)) |
| 82.38168 d | 2116 | 4.44 | 27.23 | 2 | untested (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 12, 7.1σ; another planet's transit or a gap's edge?)) |
| 38.03794 d | 1490 | 2.44 | 22.87 | 4 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 160.9; odd/even depths differ by 21.6σ; odd/even depths differ by 20.6σ (105 and 2811 ppm): an eclipsing binary at 76.0759 d?) |
| 35.01267 d | 966.4 | 3.6 | 17.67 | 5 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 182.0; odd/even depths differ by 16.8σ; odd/even depths differ by 14.8σ (179 and 1833 ppm): an eclipsing binary at 70.0253 d?) |
| 27.15498 d | 1005 | 2.9 | 16.74 | 4 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 114.6; odd/even depths differ by 8.4σ; odd/even depths differ by 6.6σ (622 and 1441 ppm): an eclipsing binary at 54.3100 d?; odd/even transits offset by -40.4 min (3.8σ): an eccentric eclipsing binary at 54.3100 d?) |

![Periodogram, K2](figures/residual_k2.svg)

