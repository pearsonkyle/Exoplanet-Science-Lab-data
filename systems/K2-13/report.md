# K2-13

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo201629650 | 1 | 29 min | 3,428 | 2456810 to 2456890 |

## K2-13 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 19.5 | 0.02311 +0.00091 −0.00099 | 89.85 +0.10 −0.17 | 0.129 +0.136 −0.090 | 49.56 +1.81 −1.77 | 6.228 +0.202 −0.207 | 534 +43 −45 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![K2-13 b folded, K2](figures/K2-13_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-13 b subtracted; 3,350 points over 79.9292 d, white noise 109.3 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.8. Listed: 30.61495 d (576.2 ppm, SNR 13.47, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.01796 d | 1706 | 2.92 | 17.59 | 1 | threshold (1 transit with data; odd/even depths differ by 13.1σ (1689 and 6 ppm): an eclipsing binary at 72.0359 d?) |
| 29.47333 d | 1315 | 0.981 | 16.81 | 0 |  (0 transits with data) |
| 37.65943 d | 2056 | 1.79 | 16.74 | 0 |  (0 transits with data) |
| 32.35818 d | 1192 | 2.26 | 15.6 | 1 |  (1 transit with data) |
| 22.58611 d | 508.7 | 3.39 | 15.19 | 4 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 43.5; odd/even depths differ by 10.0σ; odd/even depths differ by 10.7σ (111 and 845 ppm): an eclipsing binary at 45.1722 d?) |

![Periodogram, K2](figures/residual_k2.svg)

