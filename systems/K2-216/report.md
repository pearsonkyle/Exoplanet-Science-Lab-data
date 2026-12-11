# K2-216

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 418761354 | 3 | 2 min | 39,241 | 2459448 to 2460233 |
| K2 | ktwo220481411 | 1 | 29 min | 3,260 | 2457393 to 2457471 |

## K2-216 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | folded (SNR 7.19) | — | 0.02236 +0.00165 −0.00152 | 88.47 +1.08 −1.31 | 0.233 +0.193 −0.164 | 8.61 +0.35 −0.33 | 1.900 +0.097 −0.114 | 500 +77 −66 | ok, 24 windows |
| K2 | 35 | 28 | 5.49 | 0.02209 +0.00063 −0.00057 | 88.13 +1.04 −0.99 | 0.287 +0.136 −0.154 | 8.76 +0.32 −0.36 | 1.854 +0.050 −0.049 | 488 +28 −25 | ok, 28 windows |

TESS: too shallow to time transit by transit; all 36 transits folded at one period: T0 2459840.66087 ± 0.00273, P 2.1747691 ± 0.0000262 d, 488 ppm in the fold.

**All missions on one line:** 28 times over 0.2 yr; T0 2457437.537691 ± 0.001190, P 2.17475698 ± 1.1e-4 d; χ²ᵣ 2.838, scatter 19.8 min (median error 5.49 min). Flags: excess scatter.

No period stands out in the O − C.

![O − C of K2-216 b](figures/K2-216_b_oc.svg)

![K2-216 b folded, TESS](figures/K2-216_b_tess_fold.svg)

![K2-216 b folded, K2](figures/K2-216_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-216 b subtracted; 39,083 points over 785.282 d, white noise 2148 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.84969 d | 829.1 | 5.94 | 7.94 | 3 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 2, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (563 and 1413 ppm): an eclipsing binary at 33.6994 d?) |
| 23.73341 d | 1260 | 2.15 | 7.029 | 3 | candidate (single event: one transit carries 72% of the SNR²) |
| 14.79452 d | 844.2 | 2.32 | 6.872 | 6 | candidate (single event: one transit carries 65% of the SNR²) |
| 5.488982 d | 450.5 | 3.46 | 6.186 | 11 | candidate |
| 8.423747 d | 469.7 | 5.43 | 5.934 | 7 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 5, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (839 and 64 ppm): an eclipsing binary at 16.8475 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-216 b subtracted; 3,153 points over 78.0491 d, white noise 82.14 ppm; periods 0.5 to 39.025 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.13765 d | 975.8 | 1.77 | 17.4 | 1 | threshold (1 transit with data) |
| 17.40133 d | 1001 | 0.954 | 16.13 | 0 | residue (0 transits with data) |
| 34.80402 d | 1090 | 1.2 | 14.98 | 0 |  (0 transits with data) |
| 19.86317 d | 2183 | 0.698 | 13.84 | 0 | residue (0 transits with data) |
| 18.5794 d | 489.4 | 1.82 | 13.83 | 4 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 2, 7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 8.1σ (168 and 747 ppm): an eclipsing binary at 37.1588 d?) |

![Periodogram, K2](figures/residual_k2.svg)

