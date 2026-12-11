# K2-37

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 68504570 | 1 | 2 min | 12,378 | 2460775 to 2460799 |
| K2 | ktwo203826436 | 1 | 29 min | 2,399 | 2456894 to 2456964 |

## K2-37 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| K2 | 12 | folded (SNR 11.8) | — | 0.02163 +0.00123 −0.00149 | 86.43 +0.29 −0.25 | 0.837 +0.022 −0.052 | 13.29 +0.60 −0.50 | 1.489 +0.169 −0.061 | 468 +55 −62 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2456929.22340 ± 0.00239, P 4.4381148 ± 0.00056 d, 259 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-37 b folded, K2](figures/K2-37_b_k2_fold.svg)

## K2-37 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.24) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 7 | 4.45 | 0.02823 +0.00068 −0.00065 | 89.36 +0.45 −0.48 | 0.187 +0.137 −0.133 | 16.70 +0.50 −0.52 | 2.952 +0.078 −0.075 | 797 +39 −36 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.24; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.1 yr; T0 2456911.714441 ± 0.001300, P 6.42996728 ± 6.3e-4 d; χ²ᵣ 1.437, scatter 7.249 min (median error 4.45 min). No flag.

![O − C of K2-37 c](figures/K2-37_c_oc.svg)

![K2-37 c folded, K2](figures/K2-37_c_k2_fold.svg)

## K2-37 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 6.39 | 0.03164 +0.00097 −0.00097 | 88.50 +0.13 −0.13 | 0.749 +0.033 −0.039 | 28.64 +1.25 −1.19 | 2.664 +0.117 −0.099 | 1001 +62 −60 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2456935.406203 ± 0.001820, P 14.08212852 ± 2.1e-3 d; χ²ᵣ 0.7135, scatter 3.083 min (median error 6.39 min). No flag.

![O − C of K2-37 d](figures/K2-37_d_oc.svg)

![K2-37 d folded, K2](figures/K2-37_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-37 b, K2-37 c, K2-37 d subtracted; 12,308 points over 23.8638 d, white noise 2597 ppm; periods 0.5 to 11.696 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.614268 d | 2515 | 0.243 | 5.529 | 7 | candidate |
| 10.27977 d | 2486 | 0.765 | 5.271 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 2.238188 d | 1626 | 0.388 | 4.899 | 8 | alias |
| 2.379285 d | 1237 | 0.672 | 4.897 | 8 | candidate |
| 3.921639 d | 1075 | 1.78 | 4.879 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-37 b, K2-37 c, K2-37 d subtracted; 2,243 points over 65.5042 d, white noise 156.3 ppm; periods 0.5 to 29.481 d; the periodogram's noise floor is SNR 5.26. Listed: 20.76711 d (742.3 ppm, SNR 20.45, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.76711 d | 742.3 | 5.05 | 20.45 | 2 | threshold (single event: one transit carries 72% of the SNR²) |
| 26.10359 d | 803.4 | 4.2 | 17.36 | 1 |  (1 transit with data; odd/even depths differ by 9.0σ (42 and 805 ppm): an eclipsing binary at 52.2072 d?) |
| 18.78748 d | 615.9 | 4.14 | 17.13 | 2 | residue (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.5σ (393 and 736 ppm): an eclipsing binary at 37.5750 d?) |
| 7.778103 d | 282.9 | 4.48 | 13.65 | 6 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 8.3σ (461 and 118 ppm): an eclipsing binary at 15.5562 d?; secondary eclipse at phase 0.260, 58% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 10.38453 d | 318.9 | 4.19 | 13.2 | 5 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 64.2; odd/even depths differ by 15.6σ; odd/even depths differ by 14.1σ (764 and 89 ppm): an eclipsing binary at 20.7691 d?) |

![Periodogram, K2](figures/residual_k2.svg)

