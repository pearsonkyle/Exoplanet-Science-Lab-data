# K2-346

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14570099 | 6 | 2 min, 3 min | 78,799 | 2459500 to 2461063 |
| K2 | ktwo212132195 | 2 | 29 min | 5,410 | 2457140 to 2458302 |

## K2-346 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | folded (SNR 10.3) | — | 0.03227 +0.00181 −0.00172 | 89.19 +0.10 −0.07 | 0.668 +0.052 −0.079 | 47.37 +0.90 −0.80 | 3.328 +0.234 −0.190 | 1042 +120 −108 | ok, 5 windows |
| K2 | 4 | 4 | 7.17 | 0.03188 +0.00083 −0.00094 | 89.20 +0.05 −0.05 | 0.663 +0.033 −0.037 | 47.29 +0.81 −0.77 | 3.335 +0.125 −0.095 | 1017 +54 −59 | ok, 4 windows |

TESS: too shallow to time transit by transit; all 6 transits folded at one period: T0 2460281.51890 ± 0.00313, P 26.1946366 ± 0.000182 d, 969 ppm in the fold.

**All missions on one line:** 4 times over 3.1 yr; T0 2457504.920351 ± 0.005370, P 26.19438322 ± 2.8e-4 d; χ²ᵣ 10.86, scatter 15.65 min (median error 7.17 min). No flag.

![O − C of K2-346 b](figures/K2-346_b_oc.svg)

![K2-346 b folded, TESS](figures/K2-346_b_tess_fold.svg)

![K2-346 b folded, K2](figures/K2-346_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-346 b subtracted; 78,496 points over 1562.55 d, white noise 1811 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.12429 d | 973.2 | 1.02 | 6.36 | 6 | candidate |
| 32.23422 d | 1165 | 1.4 | 6.169 | 3 | candidate |
| 6.012688 d | 607 | 0.648 | 5.793 | 20 | candidate |
| 18.80043 d | 1078 | 1.03 | 5.779 | 4 | candidate |
| 21.06317 d | 826.1 | 1.07 | 5.591 | 6 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-346 b subtracted; 5,254 points over 1162.71 d, white noise 83.5 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 9.03. Listed: 72.57385 d (957.6 ppm, SNR 24.35, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.70055 d | 975.2 | 2.19 | 26.95 | 4 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 185.5; odd/even depths differ by 23.5σ; odd/even depths differ by 25.8σ (1749 and 92 ppm): an eclipsing binary at 45.4011 d?) |
| 36.66134 d | 1784 | 1.84 | 26.3 | 1 | alias (1 transit with data) |
| 34.28483 d | 1701 | 2.16 | 26.18 | 1 |  (1 transit with data) |
| 23.68793 d | 768.5 | 2.86 | 24.76 | 4 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 204.4; odd/even depths differ by 24.7σ; odd/even depths differ by 26.2σ (1596 and 2 ppm): an eclipsing binary at 47.3759 d?) |
| 72.57385 d | 957.6 | 3.86 | 24.35 | 2 | candidate (single event: one transit carries 64% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

