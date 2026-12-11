# HD 137496

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 346250894 | 1 | 2 min | 12,455 | 2460775 to 2460800 |
| K2 | ktwo249910734 | 1 | 29 min | 3,916 | 2457989 to 2458077 |

## HD 137496 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.87) | — | — | — | — | — | — | — | not run |
| K2 | 52 | folded (SNR 12.8) | — | 0.00787 +0.00033 −0.00033 | 86.20 +2.32 −2.17 | 0.245 +0.136 −0.149 | 3.70 +0.08 −0.08 | 3.304 +0.106 −0.122 | 62 +5 −5 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.87; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 54 transits folded at one period: T0 2458032.64493 ± 0.00284, P 1.6211994 ± 0.000182 d, 64.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 137496 b folded, K2](figures/HD_137496_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 137496 b subtracted; 12,384 points over 24.2703 d, white noise 714.6 ppm; periods 0.5 to 11.658 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.499199 d | 414.7 | 0.287 | 4.623 | 11 | unstable |
| 1.1339 d | 153 | 1.51 | 4.532 | 15 | candidate |
| 0.8650894 d | 104.2 | 2.18 | 4.39 | 21 | candidate |
| 1.167108 d | 187.1 | 1.03 | 4.254 | 13 | candidate |
| 1.236642 d | 314.5 | 0.379 | 4.199 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 137496 b subtracted; 3,848 points over 87.8364 d, white noise 51.56 ppm; periods 0.5 to 43.918 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.26782 d | 317.8 | 1.24 | 8.342 | 1 |  (1 transit with data) |
| 36.04416 d | 172.7 | 2.56 | 7.52 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (57 and 243 ppm): an eclipsing binary at 72.0883 d?) |
| 25.39143 d | 140.9 | 2.93 | 7.262 | 4 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 3, -3.4σ; another planet's transit or a gap's edge?)) |
| 22.63403 d | 159.2 | 2.38 | 6.939 | 3 | candidate (single event: one transit carries 78% of the SNR²) |
| 17.84895 d | 124.9 | 2.39 | 6.869 | 5 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

