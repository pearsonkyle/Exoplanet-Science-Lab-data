# K2-205

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 344661825 | 3 | 2 min | 40,114 | 2459448 to 2460233 |
| K2 | ktwo220211923 | 1 | 29 min | 3,090 | 2457393 to 2457471 |

## K2-205 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| K2 | 2 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-205 b subtracted; 39,939 points over 785.283 d, white noise 2941 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.29662 d | 3142 | 0.739 | 7.594 | 3 | alias (single event: one transit carries 65% of the SNR²) |
| 7.905231 d | 1662 | 0.916 | 7.086 | 8 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |
| 24.97486 d | 2122 | 1.45 | 6.668 | 3 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 1, -2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.6σ (1221 and 3486 ppm): an eclipsing binary at 49.9497 d?) |
| 19.81814 d | 2040 | 1.35 | 6.653 | 3 | alias (single event: one transit carries 77% of the SNR²) |
| 23.58331 d | 1931 | 1.44 | 6.594 | 3 | alias (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1221 and 3513 ppm): an eclipsing binary at 47.1666 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-205 b subtracted; 2,911 points over 77.8652 d, white noise 118.6 ppm; periods 0.5 to 38.933 d; the periodogram's noise floor is SNR 5.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.71618 d | 3463 | 0.93 | 17.96 | 0 | alias (0 transits with data) |
| 22.17361 d | 4011 | 1.19 | 16.08 | 0 |  (0 transits with data) |
| 20.49657 d | 7724 | 0.934 | 15.07 | 0 |  (0 transits with data) |
| 15.6737 d | 2897 | 1.05 | 14.78 | 0 | threshold (0 transits with data) |
| 22.40514 d | 3243 | 1.64 | 14.18 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

