# K2-392

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 8963531 | 3 | 2 min | 40,697 | 2459448 to 2460828 |
| K2 | ktwo246084398 | 1 | 29 min | 3,203 | 2457738 to 2457817 |

## K2-392 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 4 | 11.2 | 0.01822 +0.00107 −0.00105 | 88.39 +0.50 −0.56 | 0.690 +0.099 −0.155 | 24.17 +3.25 −3.42 | 3.676 +0.218 −0.214 | 332 +40 −37 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2457770.469460 ± 0.003930, P 15.40139353 ± 2.6e-3 d; χ²ᵣ 1.055, scatter 8.25 min (median error 11.2 min). No flag.

![O − C of K2-392 b](figures/K2-392_b_oc.svg)

![K2-392 b folded, K2](figures/K2-392_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-392 b subtracted; 40,492 points over 1380.24 d, white noise 3613 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.3207 d | 4153 | 1.06 | 8.052 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 13.85327 d | 4005 | 1.78 | 7.425 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 13.32859 d | 2524 | 1.48 | 7.359 | 4 | alias |
| 14.10985 d | 2728 | 1.26 | 7.086 | 4 | unstable (single event: one transit carries 50% of the SNR²) |
| 12.4903 d | 2420 | 1.91 | 7.037 | 4 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-392 b subtracted; 3,128 points over 78.8052 d, white noise 108.4 ppm; periods 0.5 to 39.403 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.71156 d | 1391 | 3.12 | 18.47 | 1 | threshold (1 transit with data) |
| 35.9456 d | 1397 | 3.02 | 18.4 | 1 | alias (1 transit with data; odd/even depths differ by 12.2σ (1404 and 85 ppm): an eclipsing binary at 71.8912 d?) |
| 31.39262 d | 1542 | 1.04 | 17.38 | 0 | alias (0 transits with data) |
| 25.51039 d | 1549 | 1.04 | 17.19 | 0 |  (0 transits with data) |
| 23.56738 d | 1556 | 1.04 | 17.16 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

