# K2-28

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 39926974 | 2 | 2 min | 25,385 | 2459448 to 2460829 |
| K2 | ktwo206318379 | 1 | 29 min | 2,909 | 2456977 to 2457046 |

## K2-28 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 12.2) | — | 0.07782 +0.00421 −0.00420 | 88.27 +0.99 −0.83 | 0.499 +0.158 −0.263 | 16.46 +1.66 −1.88 | 1.005 +0.053 −0.049 | 6056 +674 −637 | ok, 15 windows |
| K2 | 15 | 14 | 1.68 | 0.07472 +0.00263 −0.00266 | 88.17 +0.82 −0.72 | 0.534 +0.129 −0.208 | 16.67 +1.77 −1.86 | 0.970 +0.033 −0.032 | 5584 +400 −391 | ok, 14 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2460138.08749 ± 0.000806, P 2.2604403 ± 0.00000457 d, 6360 ppm in the fold.

**All missions on one line:** 14 times over 0.2 yr; T0 2457007.375829 ± 0.000321, P 2.26040333 ± 3.7e-5 d; χ²ᵣ 1.044, scatter 1.893 min (median error 1.68 min). No flag.

No period stands out in the O − C.

![O − C of K2-28 b](figures/K2-28_b_oc.svg)

![K2-28 b folded, TESS](figures/K2-28_b_tess_fold.svg)

![K2-28 b folded, K2](figures/K2-28_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-28 b subtracted; 25,267 points over 1380.81 d, white noise 8665 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.935524 d | 5236 | 1.45 | 6.271 | 3 | alias (single event: one transit carries 53% of the SNR²) |
| 0.7444037 d | 3625 | 0.219 | 6.178 | 48 | candidate |
| 0.5045342 d | 3356 | 0.165 | 6.012 | 70 | candidate |
| 1.336591 d | 4027 | 0.302 | 5.985 | 27 | candidate |
| 1.848321 d | 2940 | 0.795 | 5.868 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-28 b subtracted; 2,815 points over 69.0797 d, white noise 485.8 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 7.06. Listed: 14.40173 d (5677 ppm, SNR 21.54, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.20827 d | 14050 | 1.46 | 26.12 | 1 | alias (1 transit with data) |
| 23.99235 d | 13740 | 1.66 | 26.03 | 1 |  (1 transit with data) |
| 24.24954 d | 12100 | 2.32 | 25.19 | 1 | residue (1 transit with data) |
| 15.67667 d | 15960 | 0.688 | 24.66 | 0 | alias (0 transits with data) |
| 16.41499 d | 15870 | 0.699 | 24.66 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

