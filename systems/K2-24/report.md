# K2-24

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo203771098 | 1 | 29 min | 2,122 | 2456895 to 2456970 |

## K2-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 2.07 | 0.04384 +0.00058 −0.00065 | 89.09 +0.11 −0.10 | 0.442 +0.043 −0.047 | 27.80 +0.53 −0.56 | 5.462 +0.066 −0.064 | 1922 +51 −57 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![K2-24 b folded, K2](figures/K2-24_b_k2_fold.svg)

## K2-24 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 1 | 1 | 0.8 | 0.06264 +0.00055 −0.00048 | 89.28 +0.05 −0.05 | 0.552 +0.026 −0.028 | 44.54 +0.86 −0.81 | 6.476 +0.049 −0.047 | 3924 +70 −60 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![K2-24 c folded, K2](figures/K2-24_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-24 b, K2-24 c subtracted; 1,948 points over 64.8504 d, white noise 722.3 ppm; periods 0.5 to 24.942 d; the periodogram's noise floor is SNR 5.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.2148 d | 370.6 | 3.92 | 14.87 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 20.55094 d | 369.9 | 3.7 | 14.76 | 3 | residue (single event: one transit carries 58% of the SNR²) |
| 17.52448 d | 404.4 | 3.5 | 12.89 | 3 | alias (single event: one transit carries 77% of the SNR²) |
| 9.892399 d | 255.3 | 4.06 | 12.61 | 4 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?); odd/even transits offset by 107.4 min (12.4σ): an eccentric eclipsing binary at 19.7848 d?) |
| 19.80405 d | 333.7 | 3.08 | 12.61 | 2 | unstable (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 4.0σ (435 and 223 ppm): an eclipsing binary at 39.6081 d?) |

![Periodogram, K2](figures/residual_k2.svg)
