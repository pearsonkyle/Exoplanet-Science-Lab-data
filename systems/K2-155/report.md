# K2-155

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 17307715 | 5 | 2 min, 3 min | 58,983 | 2459474 to 2461062 |
| K2 | ktwo210897587 | 1 | 29 min | 3,416 | 2457821 to 2457901 |

## K2-155 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | folded (SNR 9.26) | — | 0.01516 +0.00022 −0.00053 | 89.56 +0.31 −0.50 | 0.160 +0.179 −0.114 | 20.74 +1.48 −1.34 | 2.310 +0.168 −0.165 | 230 +7 −16 | ok, 14 windows |
| K2 | 12 | 10 | 4.97 | 0.02579 +0.00069 −0.00067 | 89.28 +0.50 −0.54 | 0.268 +0.181 −0.183 | 21.55 +0.93 −1.32 | 2.212 +0.062 −0.062 | 665 +36 −34 | ok, 10 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2460267.55559 ± 0.00258, P 6.3441577 ± 0.0000358 d, 893 ppm in the fold.

**All missions on one line:** 10 times over 0.2 yr; T0 2457856.778134 ± 0.001320, P 6.34385392 ± 4.2e-4 d; χ²ᵣ 1.814, scatter 17.79 min (median error 4.97 min). No flag.

No period stands out in the O − C.

![O − C of K2-155 b](figures/K2-155_b_oc.svg)

![K2-155 b folded, TESS](figures/K2-155_b_tess_fold.svg)

![K2-155 b folded, K2](figures/K2-155_b_k2_fold.svg)

## K2-155 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | folded (SNR 8.04) | — | 0.02809 +0.00169 −0.00179 | 89.67 +0.22 −0.31 | 0.201 +0.171 −0.136 | 34.36 +1.81 −1.66 | 3.069 +0.138 −0.140 | 789 +98 −97 | ok, 9 windows |
| K2 | 5 | 5 | 3.54 | 0.03254 +0.00072 −0.00074 | 89.64 +0.25 −0.30 | 0.223 +0.169 −0.150 | 35.24 +1.24 −1.68 | 3.003 +0.082 −0.071 | 1059 +47 −48 | ok, 5 windows |

TESS: too shallow to time transit by transit; all 9 transits folded at one period: T0 2460266.63424 ± 0.00417, P 13.8533868 ± 0.000126 d, 790 ppm in the fold.

**All missions on one line:** 5 times over 0.2 yr; T0 2457856.129599 ± 0.001130, P 13.85360323 ± 7.8e-4 d; χ²ᵣ 0.365, scatter 2.858 min (median error 3.54 min). No flag.

![O − C of K2-155 c](figures/K2-155_c_oc.svg)

![K2-155 c folded, TESS](figures/K2-155_c_tess_fold.svg)

![K2-155 c folded, K2](figures/K2-155_c_k2_fold.svg)

## K2-155 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 4.84 | 0.02900 +0.00094 −0.00080 | 89.81 +0.12 −0.15 | 0.239 +0.167 −0.156 | 72.77 +3.07 −4.07 | 4.245 +0.125 −0.137 | 841 +55 −46 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-155 d folded, K2](figures/K2-155_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-155 b, K2-155 c, K2-155 d subtracted; 58,712 points over 1587.7 d, white noise 2315 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 152. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.62177 d | 208300 | 1.25 | 543.5 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 688.7σ; another planet's transit or a gap's edge?)) |
| 62.38343 d | 208200 | 1.25 | 543.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 687.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 822.6σ; odd/even depths differ by 834.3σ (710598 and 1672 ppm): an eclipsing binary at 124.7669 d?) |
| 52.7862 d | 208200 | 1.25 | 543.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 688.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 822.8σ; odd/even depths differ by 834.2σ (710400 and 1672 ppm): an eclipsing binary at 105.5724 d?) |
| 57.18505 d | 208300 | 1.25 | 543.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 688.7σ; another planet's transit or a gap's edge?)) |
| 63.95463 d | 202500 | 1.25 | 535.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 696.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 828.0σ; odd/even depths differ by 839.6σ (710430 and 1266 ppm): an eclipsing binary at 127.9093 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-155 b, K2-155 c, K2-155 d subtracted; 3,309 points over 79.5407 d, white noise 105.1 ppm; periods 0.5 to 39.77 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.25138 d | 1303 | 5.31 | 30.57 | 1 | threshold (1 transit with data) |
| 38.64957 d | 1317 | 4.85 | 30.11 | 1 | unstable (1 transit with data) |
| 27.83939 d | 818.4 | 4.36 | 25.79 | 3 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 143.3; odd/even depths differ by 16.3σ; odd/even depths differ by 16.2σ (1383 and 350 ppm): an eclipsing binary at 55.6788 d?) |
| 30.7554 d | 1078 | 4.14 | 25.07 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.4σ; odd/even depths differ by 13.5σ (1377 and -31 ppm): an eclipsing binary at 61.5108 d?) |
| 20.03538 d | 649.3 | 4.41 | 24.93 | 4 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 184.2; odd/even depths differ by 22.1σ; odd/even depths differ by 20.6σ (13 and 1105 ppm): an eclipsing binary at 40.0708 d?) |

![Periodogram, K2](figures/residual_k2.svg)
