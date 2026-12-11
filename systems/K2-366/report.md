# K2-366

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49512708 | 1 | 2 min | 12,722 | 2460775 to 2460800 |
| K2 | ktwo205111664 | 1 | 29 min | 2,305 | 2456894 to 2456971 |

## K2-366 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 7.24 | 0.02345 +0.00156 −0.00170 | 88.52 +0.40 −0.42 | 0.714 +0.089 −0.129 | 27.50 +3.60 −3.55 | 3.253 +0.218 −0.206 | 550 +76 −77 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-366 b folded, K2](figures/K2-366_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-366 b subtracted; 12,651 points over 24.3388 d, white noise 2398 ppm; periods 0.5 to 11.928 d; the periodogram's noise floor is SNR 2.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.93435 d | 1832 | 0.333 | 5.663 | 7 | candidate |
| 0.6447074 d | 1074 | 0.232 | 5.447 | 27 | candidate |
| 1.158201 d | 1479 | 0.164 | 4.861 | 16 | candidate |
| 2.774678 d | 1466 | 0.386 | 4.767 | 7 | candidate |
| 5.369092 d | 1119 | 0.948 | 4.39 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-366 b subtracted; 2,146 points over 65.1364 d, white noise 305.4 ppm; periods 0.5 to 27.819 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.28696 d | 724.7 | 0.867 | 7.804 | 0 |  (0 transits with data) |
| 21.88304 d | 453.3 | 3.32 | 7.661 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 16.2159 d | 421.8 | 2.24 | 7.297 | 3 | residue (single event: one transit carries 55% of the SNR²) |
| 11.69053 d | 326.4 | 2.75 | 7.243 | 5 | candidate |
| 14.04117 d | 486.3 | 1.19 | 6.97 | 2 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

