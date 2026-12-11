# K2-7

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 53210555 | 5 | 2 min | 76,897 | 2458544 to 2460285 |
| K2 | ktwo201393098 | 1 | 29 min | 3,314 | 2456810 to 2456890 |

## K2-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.67) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 18.3 | 0.04101 +0.00274 −0.00278 | 88.59 +0.31 −0.23 | 0.699 +0.083 −0.136 | 26.31 +1.65 −1.35 | 7.090 +0.779 −0.666 | 1682 +232 −221 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.67; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-7 b folded, K2](figures/K2-7_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-7 b subtracted; 76,637 points over 1741.05 d, white noise 5127 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 5.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.75857 d | 2028 | 6.52 | 8.209 | 4 | candidate (single event: one transit carries 60% of the SNR²) |
| 63.98861 d | 2686 | 6.37 | 7.815 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 69.1077 d | 2686 | 6.37 | 7.814 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 71.99193 d | 2718 | 9.19 | 7.801 | 2 | untested (single event: one transit carries 72% of the SNR²) |
| 47.99462 d | 2718 | 9.19 | 7.801 | 2 | alias (single event: one transit carries 72% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-7 b subtracted; 3,207 points over 79.9292 d, white noise 245.6 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.39346 d | 7679 | 2.24 | 17.25 | 1 | alias (1 transit with data) |
| 38.32616 d | 7181 | 2.72 | 16.91 | 1 |  (1 transit with data) |
| 36.09977 d | 5378 | 3.86 | 16 | 1 | threshold (1 transit with data) |
| 22.05634 d | 5257 | 2.9 | 14.95 | 1 |  (1 transit with data) |
| 38.06729 d | 5483 | 2.3 | 14.86 | 1 | threshold (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

