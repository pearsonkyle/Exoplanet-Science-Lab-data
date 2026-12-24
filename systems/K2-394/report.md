# K2-394

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 436575927 | 4 | 2 min | 62,712 | 2459474 to 2460259 |
| K2 | ktwo246876040 | 1 | 29 min | 3,382 | 2457822 to 2457901 |

## K2-394 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 5.1) | — | — | — | — | — | — | — | not run |
| K2 | 15 | 11 | 5.75 | 0.02485 +0.00140 −0.00126 | 87.70 +0.79 −0.89 | 0.651 +0.121 −0.165 | 16.31 +2.15 −2.44 | 1.892 +0.109 −0.087 | 618 +72 −61 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.1; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 0.2 yr; T0 2457866.051687 ± 0.001850, P 5.09617891 ± 5.0e-4 d; χ²ᵣ 2.597, scatter 15.36 min (median error 5.75 min). No flag.

No period stands out in the O − C.

![O − C of K2-394 b](figures/K2-394_b_oc.svg)

![K2-394 b folded, K2](figures/K2-394_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-394 b subtracted; 62,486 points over 785.215 d, white noise 2306 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.82099 d | 1896 | 0.828 | 7.293 | 4 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 41, 3.6σ; another planet's transit or a gap's edge?)) |
| 3.759486 d | 730.3 | 0.76 | 6.353 | 24 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 208, 6.8σ; another planet's transit or a gap's edge?)) |
| 5.300676 d | 913.8 | 0.695 | 6.269 | 17 | unstable (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 148, 6.4σ; another planet's transit or a gap's edge?)) |
| 5.582581 d | 1038 | 0.6 | 6.23 | 15 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 140, 6.4σ; another planet's transit or a gap's edge?)) |
| 11.84894 d | 1397 | 0.654 | 6.201 | 8 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 66, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-394 b subtracted; 3,248 points over 79.5408 d, white noise 104.2 ppm; periods 0.5 to 39.77 d; the periodogram's noise floor is SNR 8.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.65922 d | 5829 | 4.09 | 45.26 | 1 | alias (1 transit with data; odd/even depths differ by 22.5σ (5819 and 572 ppm): an eclipsing binary at 79.3184 d?) |
| 38.65182 d | 5898 | 3.82 | 44.82 | 1 | alias (1 transit with data) |
| 36.70678 d | 5637 | 4.49 | 44.58 | 1 | alias (1 transit with data; odd/even depths differ by 25.3σ (5722 and 813 ppm): an eclipsing binary at 73.4136 d?) |
| 30.7803 d | 6198 | 2.79 | 41.88 | 1 | alias (1 transit with data) |
| 28.10535 d | 6470 | 2.42 | 39.55 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
