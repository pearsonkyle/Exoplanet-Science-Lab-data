# K2-345

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 238608004 | 4 | 2 min | 62,629 | 2459500 to 2460286 |
| K2 | ktwo212088059 | 3 | 29 min | 8,807 | 2457140 to 2458302 |

## K2-345 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| K2 | 19 | folded (SNR 16.9) | — | 0.04046 +0.00425 −0.00401 | 89.53 +0.33 −0.44 | 0.264 +0.240 −0.185 | 31.69 +0.60 −0.62 | 2.500 +0.101 −0.217 | 1637 +362 −308 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 22 transits folded at one period: T0 2457722.28953 ± 0.00126, P 10.3674491 ± 0.0000389 d, 1560 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-345 b folded, K2](figures/K2-345_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-345 b subtracted; 62,412 points over 785.185 d, white noise 11790 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.817338 d | 2221 | 0.39 | 6.128 | 106 | candidate |
| 2.524669 d | 3845 | 0.39 | 6.106 | 36 | candidate |
| 0.5435257 d | 1897 | 0.342 | 5.994 | 159 | candidate |
| 18.92844 d | 7395 | 0.83 | 5.838 | 4 | candidate |
| 6.973714 d | 3722 | 1.01 | 5.822 | 13 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-345 b subtracted; 8,558 points over 1162.08 d, white noise 410.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.09. Listed: 89.7157 d (5379 ppm, SNR 21.85, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.7157 d | 5379 | 2.49 | 21.85 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 44.84603 d | 3912 | 1.47 | 18.09 | 3 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 21, -8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.2σ; odd/even depths differ by 9.5σ (1189 and 5529 ppm): an eclipsing binary at 89.6921 d?) |
| 64.35084 d | 5885 | 1.59 | 17.53 | 1 | alias (1 transit with data) |
| 35.04549 d | 2560 | 2.22 | 16.28 | 4 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 29, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.4σ (3814 and 1146 ppm): an eclipsing binary at 70.0910 d?) |
| 54.32794 d | 3983 | 1.39 | 15.57 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)
