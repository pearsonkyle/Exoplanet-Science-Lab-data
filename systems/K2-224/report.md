# K2-224

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 32425577 | 2 | 2 min | 24,877 | 2459554 to 2460798 |
| K2 | ktwo228725972 | 1 | 29 min | 2,316 | 2457583 to 2457652 |

## K2-224 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.89) | — | — | — | — | — | — | — | not run |
| K2 | 10 | not recovered (fold SNR 5.06) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.89; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.06; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-224 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 5.29 | 0.02689 +0.00072 −0.00067 | 89.73 +0.19 −0.26 | 0.107 +0.103 −0.074 | 22.53 +0.29 −0.29 | 3.485 +0.049 −0.061 | 723 +39 −35 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2457638.890769 ± 0.003680, P 10.09534373 ± 2.9e-3 d; χ²ᵣ 3.046, scatter 13.49 min (median error 5.29 min). No flag.

![O − C of K2-224 c](figures/K2-224_c_oc.svg)

![K2-224 c folded, K2](figures/K2-224_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-224 b, K2-224 c subtracted; 24,760 points over 1243.7 d, white noise 3432 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.474991 d | 1895 | 0.55 | 5.894 | 10 | candidate |
| 3.102575 d | 1530 | 0.678 | 5.761 | 12 | candidate |
| 3.586222 d | 1608 | 0.654 | 5.708 | 11 | candidate |
| 2.933782 d | 1787 | 0.465 | 5.573 | 12 | candidate |
| 2.980426 d | 1301 | 0.935 | 5.407 | 11 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-224 b, K2-224 c subtracted; 2,232 points over 69.039 d, white noise 177 ppm; periods 0.5 to 28.648 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.38009 d | 5067 | 2.4 | 20.73 | 1 | threshold (1 transit with data) |
| 23.59854 d | 4802 | 1.86 | 19.78 | 1 | threshold (1 transit with data; odd/even depths differ by 12.1σ (213 and 4800 ppm): an eclipsing binary at 47.1971 d?) |
| 15.77475 d | 4575 | 2.57 | 19.59 | 1 | threshold (1 transit with data) |
| 23.10369 d | 4910 | 2.81 | 18.23 | 1 | threshold (1 transit with data) |
| 1.717495 d | 4590 | 0.205 | 18.15 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

