# K2-321

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 277833995 | 5 | 2 min, 10 min | 61,976 | 2458518 to 2460286 |
| K2 | ktwo248480671 | 1 | 29 min | 3,317 | 2457906 to 2457985 |

## K2-321 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 11.2) | — | 0.03304 +0.00196 −0.00197 | 85.53 +0.45 −0.42 | 0.802 +0.039 −0.047 | 10.31 +0.59 −0.53 | 1.115 +0.062 −0.068 | 1091 +133 −126 | ok, 44 windows |
| K2 | 26 | folded (SNR 15) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; all 58 transits folded at one period: T0 2459402.85656 ± 0.00109, P 2.2979739 ± 0.00000491 d, 969 ppm in the fold.

K2: too shallow to time transit by transit; all 35 transits folded at one period: T0 2457945.93450 ± 0.000876, P 2.2980183 ± 0.0000883 d, 980 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-321 b folded, TESS](figures/K2-321_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-321 b subtracted; 61,766 points over 1767.6 d, white noise 2906 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.275205 d | 554 | 0.399 | 5.169 | 72 | candidate |
| 0.759457 d | 311 | 0.647 | 4.666 | 131 | alias |
| 4.201232 d | 593.7 | 0.977 | 4.55 | 22 | alias |
| 1.648036 d | 929.7 | 0.135 | 4.397 | 50 | candidate |
| 1.034391 d | 442.8 | 0.358 | 4.313 | 85 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-321 b subtracted; 3,180 points over 79.0304 d, white noise 222.3 ppm; periods 0.5 to 39.515 d; the periodogram's noise floor is SNR 12. Listed: 18.17874 d (2884 ppm, SNR 29.7, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.39047 d | 13780 | 5.57 | 76.21 | 1 | threshold (1 transit with data) |
| 31.50586 d | 13950 | 4.45 | 67.31 | 1 | alias (1 transit with data) |
| 27.42476 d | 8151 | 5.54 | 59.98 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -36.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.1σ; odd/even depths differ by 44.8σ (649 and 13851 ppm): an eclipsing binary at 54.8495 d?; secondary eclipse at phase 0.422, 28% of the transit's depth (SNR 18.1): a companion that bright is a star (eclipsing binary)) |
| 15.72814 d | 16790 | 0.636 | 46.5 | 0 | alias (0 transits with data) |
| 13.85675 d | 4754 | 4.41 | 44.96 | 4 | alias (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 944.8; odd/even depths differ by 6.6σ; odd/even depths differ by 7.3σ (3639 and 5386 ppm): an eclipsing binary at 27.7135 d?; odd/even transits offset by 36.2 min (3.3σ): an eccentric eclipsing binary at 27.7135 d?) |

![Periodogram, K2](figures/residual_k2.svg)

