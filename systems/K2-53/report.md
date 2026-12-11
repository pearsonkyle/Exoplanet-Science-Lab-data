# K2-53

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo204890128 | 1 | 29 min | 2,403 | 2456894 to 2456972 |

## K2-53 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 4 | folded (SNR 7.96) | — | 0.02563 +0.00288 −0.00304 | 89.43 +0.41 −0.64 | 0.257 +0.292 −0.186 | 25.96 +0.64 −0.61 | 3.538 +0.143 −0.448 | 657 +156 −147 | ok, 3 windows |

K2: too shallow to time transit by transit; all 6 transits folded at one period: T0 2456933.00898 ± 0.0039, P 12.1695043 ± 0.00252 d, 1500 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-53 b folded, K2](figures/K2-53_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-53 b subtracted; 2,251 points over 65.1364 d, white noise 647.4 ppm; periods 0.5 to 28.56 d; the periodogram's noise floor is SNR 4.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.30002 d | 2427 | 2.44 | 10.97 | 2 | residue (single event: one transit carries 64% of the SNR²) |
| 5.849386 d | 1403 | 1.8 | 10.33 | 5 | alias |
| 20.0753 d | 1935 | 2.8 | 10.15 | 2 | residue (single event: one transit carries 71% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (2643 and 1423 ppm): an eclipsing binary at 40.1506 d?) |
| 7.847401 d | 1392 | 1.67 | 9.905 | 7 | candidate (one transit deviates (epoch 5, -3.1σ; another planet's transit or a gap's edge?)) |
| 17.84401 d | 2310 | 1.41 | 9.884 | 2 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

