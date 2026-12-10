# GJ 1252

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 370133522 | 8 | 2 min | 124,709 | 2458654 to 2461233 |

## GJ 1252 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 341 | folded (SNR 49.1) | — | 0.02792 +0.00038 −0.00037 | 85.56 +1.10 −0.88 | 0.393 +0.064 −0.088 | 5.07 +0.17 −0.15 | 0.748 +0.007 −0.007 | 780 +21 −21 | ok, 339 windows |

TESS: too shallow to time transit by transit; all 393 transits folded at one period: T0 2459943.49096 ± 0.000657, P 0.5182419 ± 4.57e-7 d, 832 ppm in the fold.

**Timing:** no transit could be timed one by one.

![GJ 1252 b folded, TESS](figures/GJ_1252_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 1252 b subtracted; 124,154 points over 2578.87 d, white noise 1186 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.98. Listed: 65.68875 d (1568 ppm, SNR 10.03, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.11536 d | 1729 | 1.64 | 11 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 36, 4.0σ; another planet's transit or a gap's edge?)) |
| 67.15064 d | 1783 | 1.07 | 10.43 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 5, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.3σ (882 and 2706 ppm): an eclipsing binary at 134.3013 d?) |
| 80.06422 d | 1783 | 1.07 | 10.43 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 4, -3.7σ; another planet's transit or a gap's edge?)) |
| 93.8817 d | 1709 | 1.17 | 10.29 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 26, 4.1σ; another planet's transit or a gap's edge?)) |
| 65.68875 d | 1568 | 0.968 | 10.03 | 3 | candidate (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 24.7) |

![Periodogram, TESS](figures/residual_tess.svg)

