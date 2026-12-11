# K2-159

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 35064295 | 2 | 2 min | 26,159 | 2459554 to 2460799 |
| K2 | ktwo201225286 | 1 | 29 min | 2,398 | 2457583 to 2457652 |

## K2-159 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 7.14 | 0.02406 +0.00067 −0.00068 | 89.15 +0.19 −0.15 | 0.388 +0.068 −0.084 | 26.30 +0.38 −0.38 | 3.420 +0.101 −0.096 | 579 +33 −32 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457636.195405 ± 0.002430, P 12.42109485 ± 1.4e-3 d; χ²ᵣ 1.957, scatter 7.928 min (median error 7.14 min). No flag.

![O − C of K2-159 b](figures/K2-159_b_oc.svg)

![K2-159 b folded, K2](figures/K2-159_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-159 b subtracted; 26,026 points over 1245.07 d, white noise 1908 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.34949 d | 1408 | 0.785 | 6.088 | 4 | candidate |
| 7.134631 d | 1000 | 1.63 | 6.028 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 8.786208 d | 1782 | 0.519 | 5.952 | 4 | candidate |
| 9.057156 d | 673.1 | 3.25 | 5.94 | 4 | candidate |
| 7.729349 d | 667.7 | 3.35 | 5.862 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-159 b subtracted; 2,335 points over 69.0389 d, white noise 72.61 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 2.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.38207 d | 692 | 1.67 | 7.324 | 1 |  (1 transit with data; odd/even depths differ by 3.3σ (881 and 312 ppm): an eclipsing binary at 34.7641 d?) |
| 12.94462 d | 697 | 0.922 | 7.131 | 0 |  (0 transits with data) |
| 10.80156 d | 299.4 | 2.89 | 6.727 | 5 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 2, 3.4σ; another planet's transit or a gap's edge?)) |
| 21.5975 d | 420.8 | 3.82 | 6.231 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 10.52749 d | 420.9 | 1.01 | 5.832 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

