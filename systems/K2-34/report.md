# K2-34

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178217113 | 6 | 2 min, 3 min | 78,791 | 2459500 to 2461063 |
| K2 | ktwo212110888 | 3 | 29 min, 59 s | 186,589 | 2457140 to 2458302 |

## K2-34 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | 38 | 1.7 | 0.08976 +0.00070 −0.00069 | 82.62 +0.23 −0.24 | 0.835 +0.010 −0.011 | 6.49 +0.13 −0.13 | 2.498 +0.021 −0.021 | 8056 +126 −124 | ok, 38 windows |
| K2 | 69 | 68 | 0.459 | 0.09022 +0.00031 −0.00033 | 82.53 +0.07 −0.07 | 0.840 +0.003 −0.003 | 6.46 +0.03 −0.04 | 2.487 +0.005 −0.004 | 8139 +56 −60 | ok, 68 windows |

K2 fit: Short cadence binned to 300 s in 43 windows (the model integrates over the longer exposure).

**All missions on one line:** 106 times over 10.7 yr; T0 2457911.229694 ± 0.000039, P 2.99563597 ± 2.0e-7 d; χ²ᵣ 1.448, scatter 2.417 min (median error 1.33 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2.988 ± 10.9 ms/yr (ΔBIC 4.554).

![O − C of K2-34 b](figures/K2-34_b_oc.svg)

![K2-34 b folded, TESS](figures/K2-34_b_tess_fold.svg)

![K2-34 b folded, K2](figures/K2-34_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-34 b subtracted; 78,482 points over 1562.55 d, white noise 1855 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 8.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.46483 d | 4912 | 1.39 | 20.41 | 2 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 24, -6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.7σ (7197 and 2541 ppm): an eclipsing binary at 126.9297 d?) |
| 51.56484 d | 3372 | 1.34 | 17.19 | 3 | alias (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 99.6) |
| 55.76375 d | 4057 | 1.34 | 17.08 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 13, 9.5σ; another planet's transit or a gap's edge?)) |
| 58.93164 d | 3412 | 1.39 | 17.01 | 3 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 110.0) |
| 65.70795 d | 3999 | 1.35 | 16.91 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.3σ (7284 and 992 ppm): an eclipsing binary at 131.4159 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-34 b subtracted; 185,528 points over 1162.48 d, white noise 274.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 20.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.80308 d | 20840 | 1.49 | 140.9 | 1 | alias (1 transit with data; odd/even depths differ by 95.3σ (406 and 20922 ppm): an eclipsing binary at 189.6062 d?) |
| 68.61947 d | 20630 | 1.76 | 133.1 | 1 | threshold (1 transit with data; odd/even depths differ by 73.5σ (201 and 20674 ppm): an eclipsing binary at 137.2389 d?) |
| 97.81803 d | 20690 | 1.83 | 131.3 | 1 | alias (1 transit with data) |
| 67.71377 d | 16900 | 1.33 | 130.6 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -58.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 66.1σ; odd/even depths differ by 67.1σ (21309 and 855 ppm): an eclipsing binary at 135.4275 d?) |
| 46.14905 d | 9240 | 1.31 | 97.27 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -71.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.3σ (4840 and 9251 ppm): an eclipsing binary at 92.2981 d?; secondary eclipse at phase 0.245, 31% of the transit's depth (SNR 35.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, K2](figures/residual_k2.svg)

