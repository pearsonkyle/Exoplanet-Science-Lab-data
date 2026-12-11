# HAT-P-63

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 325670253 | 1 | 2 min | 11,594 | 2460480 to 2460506 |

## HAT-P-63 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 2.23 | 0.12359 +0.00218 −0.00236 | 87.68 +0.37 −0.32 | 0.387 +0.049 −0.060 | 9.57 +0.12 −0.12 | 2.854 +0.042 −0.039 | 15274 +545 −579 | ok, 5 windows |

**All missions on one line:** 5 times over 0.1 yr; T0 2460490.269078 ± 0.000680, P 3.37761801 ± 2.8e-4 d; χ²ᵣ 0.3775, scatter 1.026 min (median error 2.23 min). No flag.

![O − C of HAT-P-63 b](figures/HAT-P-63_b_oc.svg)

![HAT-P-63 b folded, TESS](figures/HAT-P-63_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-63 b subtracted; 11,503 points over 26.4051 d, white noise 6103 ppm; periods 0.5 to 10.312 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7840916 d | 2450 | 0.504 | 5.163 | 20 | candidate |
| 1.042645 d | 3437 | 0.351 | 5.052 | 14 | candidate |
| 2.813848 d | 3208 | 0.92 | 4.984 | 6 | unstable |
| 3.168032 d | 3032 | 0.882 | 4.873 | 7 | residue |
| 1.094101 d | 1542 | 1.35 | 4.611 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

