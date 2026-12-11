# K2-289

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 413753029 | 1 | 2 min | 12,722 | 2460775 to 2460800 |
| K2 | ktwo205686202 | 1 | 29 min | 2,324 | 2456894 to 2456968 |

## K2-289 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 1 | 8.24 | 0.07697 +0.00556 −0.00509 | 88.76 +0.48 −0.29 | 0.492 +0.108 −0.187 | 22.62 +0.72 −0.72 | 4.279 +0.262 −0.272 | 5924 +886 −758 | ok, 1 window |
| K2 | 3 | 3 | 3.68 | 0.08523 +0.00197 −0.00219 | 88.40 +0.17 −0.15 | 0.626 +0.043 −0.053 | 22.50 +0.83 −0.74 | 3.953 +0.119 −0.102 | 7264 +340 −368 | ok, 3 windows |

**All missions on one line:** 4 times over 10.6 yr; T0 2457081.344598 ± 0.001330, P 13.15704118 ± 2.3e-5 d; χ²ᵣ 1.284, scatter 3.138 min (median error 4.39 min). No flag.

![O − C of K2-289 b](figures/K2-289_b_oc.svg)

![K2-289 b folded, TESS](figures/K2-289_b_tess_fold.svg)

![K2-289 b folded, K2](figures/K2-289_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-289 b subtracted; 12,652 points over 24.3389 d, white noise 6327 ppm; periods 0.5 to 11.928 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.444022 d | 2838 | 1.01 | 5.007 | 7 | alias |
| 6.373229 d | 4219 | 0.81 | 5 | 3 | candidate |
| 0.9884865 d | 2466 | 0.366 | 4.808 | 18 | candidate |
| 2.019399 d | 2507 | 0.706 | 4.806 | 9 | candidate |
| 0.6593605 d | 2034 | 0.33 | 4.62 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-289 b subtracted; 2,152 points over 65.1365 d, white noise 449.1 ppm; periods 0.5 to 28.56 d; the periodogram's noise floor is SNR 5.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.03543 d | 2988 | 2.23 | 14.7 | 1 |  (1 transit with data) |
| 17.66711 d | 3068 | 2.68 | 14.59 | 1 |  (1 transit with data) |
| 28.28431 d | 2872 | 2.88 | 14.53 | 1 |  (1 transit with data) |
| 25.57144 d | 2738 | 2.79 | 14.43 | 1 |  (1 transit with data) |
| 22.98941 d | 1870 | 2.73 | 13.24 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 6.8σ (974 and 2973 ppm): an eclipsing binary at 45.9788 d?; odd/even transits offset by 31.3 min (4.3σ): an eccentric eclipsing binary at 45.9788 d?) |

![Periodogram, K2](figures/residual_k2.svg)

