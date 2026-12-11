# HIP 41378

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo211311380 | 2 | 29 min, 59 s | 76,095 | 2457140 to 2458302 |

## HIP 41378 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 7 | 7 | 4.18 | 0.01814 +0.00023 −0.00025 | 88.84 +0.08 −0.08 | 0.442 +0.025 −0.029 | 21.58 +0.21 −0.21 | 5.108 +0.053 −0.047 | 329 +9 −9 | ok, 7 windows |

**All missions on one line:** 7 times over 3.1 yr; T0 2458102.179460 ± 0.001190, P 15.57212784 ± 4.7e-5 d; χ²ᵣ 2.419, scatter 14.28 min (median error 4.18 min). No flag.

![O − C of HIP 41378 b](figures/HIP_41378_b_oc.svg)

![HIP 41378 b folded, K2](figures/HIP_41378_b_k2_fold.svg)

## HIP 41378 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | 2 | 4.88 | 0.02014 +0.00106 −0.00090 | 88.44 +0.02 −0.02 | 0.927 +0.005 −0.006 | 34.67 +0.34 −0.33 | 2.924 +0.092 −0.082 | 406 +44 −36 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![HIP 41378 c folded, K2](figures/HIP_41378_c_k2_fold.svg)

## HIP 41378 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 9.4 | 0.02604 +0.00017 −0.00018 | 89.79 +0.01 −0.01 | 0.539 +0.014 −0.015 | 147.39 +1.45 −1.34 | 12.597 +0.069 −0.066 | 678 +9 −9 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![HIP 41378 d folded, K2](figures/HIP_41378_d_k2_fold.svg)

## HIP 41378 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 1 | 1 | 4.37 | 0.03479 +0.00056 −0.00057 | 89.80 +0.01 −0.01 | 0.651 +0.016 −0.016 | 185.59 +1.83 −1.78 | 13.008 +0.173 −0.175 | 1211 +39 −39 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HIP 41378 e folded, K2](figures/HIP_41378_e_k2_fold.svg)

## HIP 41378 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 1 | 1 | 1.14 | 0.06482 +0.00036 −0.00033 | 89.95 +0.02 −0.01 | 0.182 +0.050 −0.074 | 230.58 +2.17 −2.28 | 18.847 +0.063 −0.058 | 4202 +46 −43 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HIP 41378 f folded, K2](figures/HIP_41378_f_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** HIP 41378 b, HIP 41378 c, HIP 41378 d, HIP 41378 e, HIP 41378 f subtracted; 75,769 points over 1162.71 d, white noise 47.04 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 6.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.24559 d | 363.4 | 2.81 | 20.19 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ (339 and 495 ppm): an eclipsing binary at 130.4912 d?) |
| 55.45875 d | 366.3 | 2.81 | 20.09 | 3 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 1, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.7σ (68 and 379 ppm): an eclipsing binary at 110.9175 d?) |
| 85.32196 d | 365 | 3.34 | 19.89 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 73.9457 d | 365 | 3.34 | 19.89 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 79.22754 d | 365 | 3.34 | 19.89 | 2 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

