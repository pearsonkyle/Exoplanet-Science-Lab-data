# K2-322

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 277869696 | 3 | 2 min | 46,250 | 2459527 to 2460286 |
| K2 | ktwo248558190 | 1 | 29 min | 3,415 | 2457906 to 2457985 |

## K2-322 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 8 | 7.28 | 0.03239 +0.00117 −0.00117 | 88.64 +0.18 −0.15 | 0.578 +0.054 −0.064 | 24.43 +0.67 −0.65 | 2.194 +0.083 −0.076 | 1049 +77 −75 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 0.2 yr; T0 2457946.843171 ± 0.002900, P 8.20351492 ± 1.1e-3 d; χ²ᵣ 4.004, scatter 13.7 min (median error 7.28 min). Flags: excess scatter.

![O − C of K2-322 b](figures/K2-322_b_oc.svg)

![K2-322 b folded, K2](figures/K2-322_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-322 b subtracted; 46,076 points over 758.675 d, white noise 9982 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.2278 d | 11240 | 3.94 | 8.825 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 41.51116 d | 11470 | 3.57 | 8.81 | 2 | untested (single event: one transit carries 53% of the SNR²) |
| 13.7718 d | 4129 | 4.27 | 6.978 | 4 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 2, 3.8σ; another planet's transit or a gap's edge?)) |
| 27.25533 d | 10430 | 1.31 | 6.653 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 6.135868 d | 2248 | 3.39 | 6.423 | 12 | alias (one transit deviates (epoch 6, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-322 b subtracted; 3,313 points over 79.1121 d, white noise 176.8 ppm; periods 0.5 to 39.556 d; the periodogram's noise floor is SNR 4.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.19299 d | 3518 | 2.68 | 20.81 | 1 |  (1 transit with data; odd/even depths differ by 13.3σ (3512 and -133 ppm): an eclipsing binary at 70.3860 d?) |
| 34.48218 d | 3510 | 2.45 | 20.7 | 1 |  (1 transit with data) |
| 35.48643 d | 3387 | 3.19 | 20.49 | 1 |  (1 transit with data) |
| 33.74415 d | 3397 | 3.14 | 20.46 | 1 |  (1 transit with data) |
| 32.74404 d | 3246 | 3.37 | 20.32 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

