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

**K2:** K2-350 b, K2-350 c subtracted; 6,083 points over 1029.02 d, white noise 168.5 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 9.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.69653 d | 3178 | 3.44 | 33.14 | 2 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 12, 5.2σ; another planet's transit or a gap's edge?)) |
| 70.02953 d | 4524 | 2.26 | 29.05 | 1 |  (1 transit with data) |
| 32.12164 d | 4796 | 1.94 | 25.37 | 1 |  (1 transit with data) |
| 33.14344 d | 5796 | 0.883 | 24.82 | 0 |  (0 transits with data) |
| 23.996 d | 2107 | 1.25 | 17.51 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 40, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.8σ; odd/even depths differ by 19.0σ (339 and 5014 ppm): an eclipsing binary at 47.9920 d?) |

![Periodogram, K2](figures/residual_k2.svg)
