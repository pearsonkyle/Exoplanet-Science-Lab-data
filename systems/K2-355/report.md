# K2-355

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 186853124 | 7 | 30 min, 10 min, 2 min | 43,867 | 2458492 to 2460286 |
| K2 | ktwo211525753 | 1 | 29 min | 2,153 | 2458252 to 2458302 |

## K2-355 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| K2 | 8 | not recovered (fold SNR 6.98) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.98; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-355 b subtracted; 43,630 points over 1793.88 d, white noise 4497 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 63.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.33862 d | 620200 | 0.351 | 221.7 | 1 | alias (1 transit with data) |
| 69.66016 d | 606800 | 0.351 | 216.4 | 0 | threshold (0 transits with data) |
| 99.26814 d | 375900 | 1.5 | 191.5 | 1 | threshold (1 transit with data) |
| 88.62475 d | 285800 | 0.843 | 166.1 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 8, 71.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 98.9σ; odd/even depths differ by 96.6σ (132839 and 465425 ppm): an eclipsing binary at 177.2495 d?) |
| 42.50111 d | 404900 | 0.592 | 165 | 1 | alias (1 transit with data; odd/even depths differ by 137.6σ (567341 and 23290 ppm): an eclipsing binary at 85.0022 d?; secondary eclipse at phase 0.001, 27% of the transit's depth (SNR 55.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-355 b subtracted; 2,083 points over 50.0374 d, white noise 262 ppm; periods 0.5 to 25.019 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.95344 d | 1136 | 3.42 | 7.3 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?)) |
| 6.473387 d | 719.9 | 2.4 | 7.251 | 8 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 8.1) |
| 7.137424 d | 780 | 1.96 | 6.242 | 6 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?)) |
| 4.299472 d | 646.5 | 1.8 | 6.035 | 6 | alias |
| 3.96596 d | 374 | 5.44 | 5.997 | 12 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

