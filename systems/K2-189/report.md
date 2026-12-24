# K2-189

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422349881 | 1 | 2 min | 11,604 | 2460775 to 2460799 |
| K2 | ktwo212394689 | 1 | 29 min | 3,411 | 2457217 to 2457296 |

## K2-189 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| K2 | 29 | folded (SNR 20.5) | — | 0.01523 +0.00087 −0.00078 | 88.00 +1.31 −1.23 | 0.299 +0.174 −0.193 | 8.53 +0.37 −0.30 | 2.221 +0.124 −0.128 | 232 +27 −23 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 30 transits folded at one period: T0 2457255.79216 ± 0.00178, P 2.5883098 ± 0.000202 d, 273 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-189 b folded, K2](figures/K2-189_b_k2_fold.svg)

## K2-189 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| K2 | 11 | 11 | 3.9 | 0.02644 +0.00054 −0.00051 | 87.88 +0.29 −0.25 | 0.595 +0.048 −0.059 | 16.13 +0.71 −0.63 | 2.645 +0.059 −0.057 | 699 +29 −27 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 0.2 yr; T0 2457250.136534 ± 0.000876, P 6.67930327 ± 2.6e-4 d; χ²ᵣ 1.48, scatter 4.644 min (median error 3.9 min). No flag.

No period stands out in the O − C.

![O − C of K2-189 c](figures/K2-189_c_oc.svg)

![K2-189 c folded, K2](figures/K2-189_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-189 b, K2-189 c subtracted; 11,526 points over 23.661 d, white noise 2581 ppm; periods 0.5 to 10.71 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.193637 d | 995.9 | 3.21 | 5.571 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 9.024227 d | 2730 | 0.746 | 5.549 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 1.704037 d | 914.3 | 1.1 | 4.991 | 10 | candidate |
| 1.53946 d | 786.4 | 1.2 | 4.705 | 11 | alias |
| 1.482395 d | 1033 | 0.673 | 4.628 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-189 b, K2-189 c subtracted; 3,335 points over 78.826 d, white noise 84.67 ppm; periods 0.5 to 39.413 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.93174 d | 1141 | 1.21 | 17.27 | 1 | residue (1 transit with data) |
| 35.93174 d | 465.1 | 4.03 | 16.21 | 3 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 51.7; odd/even depths differ by 8.6σ; odd/even depths differ by 8.3σ (151 and 654 ppm): an eclipsing binary at 71.8635 d?) |
| 29.18891 d | 725.7 | 3.63 | 15.56 | 1 |  (1 transit with data; odd/even depths differ by 9.2σ (122 and 825 ppm): an eclipsing binary at 58.3778 d?) |
| 10.27477 d | 549.9 | 0.845 | 14.77 | 0 | threshold (0 transits with data) |
| 11.9771 d | 263.8 | 3.29 | 12.17 | 7 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 37.4; odd/even depths differ by 7.6σ; odd/even depths differ by 6.7σ (109 and 400 ppm): an eclipsing binary at 23.9542 d?) |

![Periodogram, K2](figures/residual_k2.svg)
