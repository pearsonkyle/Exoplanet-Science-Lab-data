# HAT-P-26

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 420779000 | 1 | 2 min | 10,870 | 2459665 to 2459692 |

## HAT-P-26 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 1.61 | 0.07170 +0.00198 −0.00182 | 88.35 +1.06 −1.27 | 0.327 +0.199 −0.204 | 12.58 +0.62 −1.28 | 2.404 +0.059 −0.048 | 5141 +288 −258 | ok, 3 windows |

**All missions on one line:** 3 times over 0.0 yr; T0 2459678.893206 ± 0.000621, P 4.23438176 ± 3.5e-4 d; χ²ᵣ 0.209, scatter 0.4244 min (median error 1.61 min). No flag.

![O − C of HAT-P-26 b](figures/HAT-P-26_b_oc.svg)

![HAT-P-26 b folded, TESS](figures/HAT-P-26_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-26 b subtracted; 10,797 points over 26.1991 d, white noise 1655 ppm; periods 0.5 to 9.826 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.176808 d | 1533 | 0.289 | 5.535 | 6 | candidate |
| 1.840855 d | 791 | 0.676 | 5.028 | 8 | candidate |
| 7.374229 d | 1164 | 1.16 | 4.869 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 0.7764154 d | 622.8 | 0.418 | 4.804 | 19 | candidate |
| 2.19948 d | 652.2 | 0.99 | 4.756 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

