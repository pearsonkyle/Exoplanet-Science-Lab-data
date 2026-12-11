# K2-154

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175371068 | 2 | 2 min | 26,560 | 2459553 to 2460799 |
| K2 | ktwo228934525 | 1 | 29 min | 2,409 | 2457583 to 2457652 |

## K2-154 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.27) | — | — | — | — | — | — | — | not run |
| K2 | 15 | 14 | 5.62 | 0.02978 +0.00101 −0.00092 | 88.66 +0.66 −0.44 | 0.322 +0.105 −0.155 | 13.81 +0.24 −0.28 | 1.991 +0.066 −0.074 | 887 +61 −54 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.27; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 0.2 yr; T0 2457629.171218 ± 0.001470, P 3.67621731 ± 3.2e-4 d; χ²ᵣ 2.42, scatter 14.26 min (median error 5.62 min). No flag.

No period stands out in the O − C.

![O − C of K2-154 b](figures/K2-154_b_oc.svg)

![K2-154 b folded, K2](figures/K2-154_b_k2_fold.svg)

## K2-154 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| K2 | 7 | 7 | 3.63 | 0.03239 +0.00076 −0.00086 | 88.62 +0.14 −0.11 | 0.556 +0.038 −0.048 | 23.08 +0.42 −0.42 | 2.293 +0.063 −0.056 | 1049 +50 −55 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2457624.109638 ± 0.000928, P 7.95472949 ± 4.0e-4 d; χ²ᵣ 0.7783, scatter 2.573 min (median error 3.63 min). No flag.

![O − C of K2-154 c](figures/K2-154_c_oc.svg)

![K2-154 c folded, K2](figures/K2-154_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-154 b, K2-154 c subtracted; 26,423 points over 1245.47 d, white noise 4461 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.377603 d | 1229 | 0.735 | 5.667 | 28 | candidate |
| 1.264202 d | 1751 | 0.331 | 5.537 | 29 | candidate |
| 2.4155 d | 1200 | 1.29 | 5.386 | 15 | candidate |
| 2.580422 d | 685.4 | 3.28 | 5.136 | 16 | candidate |
| 3.144922 d | 2453 | 0.344 | 5.136 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-154 b, K2-154 c subtracted; 2,350 points over 69.0389 d, white noise 153.2 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.4049 d | 2669 | 3.82 | 20.17 | 1 |  (1 transit with data; odd/even depths differ by 12.7σ (-29 and 2707 ppm): an eclipsing binary at 54.8098 d?) |
| 14.97839 d | 3209 | 0.884 | 20 | 0 | residue (0 transits with data) |
| 24.54059 d | 3310 | 0.8 | 19.99 | 0 |  (0 transits with data) |
| 27.0175 d | 2808 | 1.64 | 19.38 | 1 |  (1 transit with data) |
| 27.98767 d | 2805 | 1.66 | 19.32 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

