# K2-183

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 60256211 | 5 | 2 min | 76,464 | 2459500 to 2460286 |
| K2 | ktwo211562654 | 2 | 29 min, 59 s | 76,046 | 2457140 to 2458302 |

## K2-183 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 227 | not recovered (fold SNR 4.5) | — | — | — | — | — | — | — | not run |
| K2 | 267 | not recovered (fold SNR 16.6) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.5; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 16.6; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-183 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| K2 | 12 | folded (SNR 14.6) | — | 0.01740 +0.00074 −0.00079 | 89.63 +0.25 −0.38 | 0.145 +0.144 −0.097 | 22.41 +0.74 −0.83 | 3.675 +0.128 −0.116 | 303 +26 −27 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 13 transits folded at one period: T0 2457719.57901 ± 0.00317, P 10.7884338 ± 0.000102 d, 563 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-183 c folded, K2](figures/K2-183_c_k2_fold.svg)

## K2-183 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 15.7) | — | 0.01983 +0.00125 −0.00112 | 89.38 +0.34 −0.29 | 0.412 +0.187 −0.217 | 38.13 +1.88 −1.63 | 4.210 +0.241 −0.438 | 393 +51 −43 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 7 transits folded at one period: T0 2457732.19622 ± 0.00342, P 22.6153586 ± 0.00023 d, 753 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-183 d folded, K2](figures/K2-183_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-183 b, K2-183 c, K2-183 d subtracted; 76,192 points over 785.078 d, white noise 3586 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.6824 d | 764.4 | 4.19 | 6.345 | 9 | residue |
| 20.23998 d | 1525 | 1.73 | 6.324 | 6 | candidate |
| 14.81288 d | 1768 | 1.44 | 6.232 | 5 | candidate |
| 31.4011 d | 1624 | 2.16 | 5.782 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 16.60129 d | 957.9 | 2.74 | 5.566 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-183 b, K2-183 c, K2-183 d subtracted; 75,793 points over 1162.69 d, white noise 358.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.9605 d | 2356 | 1.89 | 24.21 | 2 | untested (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?)) |
| 77.109 d | 2356 | 1.89 | 24.21 | 2 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?)) |
| 67.47037 d | 2356 | 1.89 | 24.21 | 2 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?)) |
| 59.97367 d | 2356 | 1.89 | 24.21 | 2 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.713, 34% of the transit's depth (SNR 9.6): a companion that bright is a star (eclipsing binary)) |
| 98.13858 d | 2340 | 1.86 | 24.16 | 2 | untested (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 5.3σ (2953 and 1876 ppm): an eclipsing binary at 196.2772 d?) |

![Periodogram, K2](figures/residual_k2.svg)

