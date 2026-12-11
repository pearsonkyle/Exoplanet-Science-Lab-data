# K2-323

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 392852196 | 3 | 2 min | 45,945 | 2459527 to 2460286 |
| K2 | ktwo248616368 | 1 | 29 min | 3,577 | 2457906 to 2457985 |

## K2-323 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 3.68 | 0.04626 +0.00081 −0.00089 | 89.76 +0.16 −0.25 | 0.150 +0.144 −0.104 | 36.29 +0.95 −1.30 | 5.421 +0.109 −0.104 | 2140 +76 −81 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457939.181643 ± 0.001480, P 24.95951729 ± 1.6e-3 d; χ²ᵣ 0.5914, scatter 2.081 min (median error 3.68 min). No flag.

![O − C of K2-323 b](figures/K2-323_b_oc.svg)

![K2-323 b folded, K2](figures/K2-323_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-323 b subtracted; 45,784 points over 758.841 d, white noise 7564 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.81447 d | 12670 | 3.04 | 16.01 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 38.30768 d | 12660 | 3.04 | 16 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 34.65933 d | 12640 | 3.04 | 16 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 31.64548 d | 12630 | 3.04 | 16 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 40.43589 d | 11840 | 3.63 | 15.99 | 2 | alias (single event: one transit carries 84% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-323 b subtracted; 3,533 points over 79.6025 d, white noise 279.8 ppm; periods 0.5 to 39.801 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5926003 d | 45170 | 0.23 | 13.74 | 0 | threshold (0 transits with data) |
| 0.61303 d | 57060 | 0.252 | 13.54 | 0 | threshold (0 transits with data) |
| 0.69476 d | 47880 | 0.242 | 13.21 | 0 | threshold (0 transits with data) |
| 0.8377392 d | 3197000 | 0.328 | 13.2 | 0 | threshold (0 transits with data) |
| 1.328141 d | 41460000000 | 0.35 | 13.2 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

