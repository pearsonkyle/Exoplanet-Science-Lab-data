# K2-136

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 18310799 | 5 | 10 min, 2 min, 3 min | 51,084 | 2459474 to 2461062 |
| K2 | ktwo247589423 | 1 | 29 min | 3,541 | 2457821 to 2457901 |

## K2-136 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| K2 | 9 | folded (SNR 7.17) | — | 0.01283 +0.00137 −0.00118 | 88.90 +0.70 −0.54 | 0.438 +0.201 −0.283 | 22.49 +0.95 −0.93 | 2.459 +0.234 −0.327 | 165 +37 −29 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2457857.71569 ± 0.00388, P 7.9970094 ± 0.00134 d, 139 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-136 b folded, K2](figures/K2-136_b_k2_fold.svg)

## K2-136 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | 5 | 6.54 | 0.04122 +0.00101 −0.00097 | 89.72 +0.19 −0.23 | 0.177 +0.138 −0.117 | 37.27 +0.91 −1.15 | 3.479 +0.070 −0.063 | 1699 +85 −79 | ok, 5 windows |
| K2 | 5 | 5 | 1.68 | 0.04052 +0.00062 −0.00059 | 89.73 +0.19 −0.22 | 0.168 +0.129 −0.117 | 37.32 +0.73 −1.05 | 3.485 +0.047 −0.041 | 1642 +51 −48 | ok, 5 windows |

**All missions on one line:** 10 times over 6.6 yr; T0 2458003.095984 ± 0.000953, P 17.30707959 ± 3.0e-5 d; χ²ᵣ 4.031, scatter 12.03 min (median error 4.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 981.3 ± 5350 ms/yr (ΔBIC 2.167).

![O − C of K2-136 c](figures/K2-136_c_oc.svg)

![K2-136 c folded, TESS](figures/K2-136_c_tess_fold.svg)

![K2-136 c folded, K2](figures/K2-136_c_k2_fold.svg)

## K2-136 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 8.35 | 0.02204 +0.00083 −0.00091 | 89.22 +0.08 −0.08 | 0.714 +0.042 −0.051 | 48.97 +2.25 −2.06 | 3.133 +0.141 −0.143 | 486 +37 −39 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457857.538303 ± 0.003490, P 25.55741284 ± 4.0e-3 d; χ²ᵣ 1.314, scatter 5.481 min (median error 8.35 min). No flag.

![O − C of K2-136 d](figures/K2-136_d_oc.svg)

![K2-136 d folded, K2](figures/K2-136_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-136 b, K2-136 c, K2-136 d subtracted; 50,836 points over 1587.71 d, white noise 1107 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 40. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.0722 d | 121000 | 0.825 | 253.3 | 1 | threshold (1 transit with data; odd/even depths differ by 166.5σ (1254 and 120828 ppm): an eclipsing binary at 80.1444 d?) |
| 42.29844 d | 121500 | 0.825 | 253.2 | 1 | threshold (1 transit with data) |
| 64.00715 d | 66500 | 0.415 | 162.7 | 2 | untested (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 131.2σ; another planet's transit or a gap's edge?)) |
| 59.08353 d | 66500 | 0.415 | 162.7 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 131.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 176.4σ; odd/even depths differ by 187.7σ (1948 and 152385 ppm): an eclipsing binary at 118.1671 d?) |
| 54.86327 d | 66500 | 0.415 | 162.7 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 131.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-136 b, K2-136 c, K2-136 d subtracted; 3,468 points over 80.2763 d, white noise 65.63 ppm; periods 0.5 to 40.138 d; the periodogram's noise floor is SNR 5.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.23193 d | 1432 | 2.67 | 25.19 | 1 | residue (1 transit with data) |
| 39.25362 d | 1484 | 2.44 | 24.72 | 1 | residue (1 transit with data) |
| 29.43041 d | 1460 | 2.43 | 24.63 | 1 | residue (1 transit with data) |
| 37.53678 d | 1419 | 2.42 | 24.59 | 1 | residue (1 transit with data; secondary eclipse at phase 0.430, 29% of the transit's depth (SNR 10.6): a companion that bright is a star (eclipsing binary)) |
| 29.72494 d | 1436 | 2.24 | 24.16 | 1 | residue (1 transit with data; odd/even depths differ by 13.4σ (229 and 1498 ppm): an eclipsing binary at 59.4499 d?) |

![Periodogram, K2](figures/residual_k2.svg)

