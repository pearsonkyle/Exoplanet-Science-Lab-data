# K2-409

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 432261603 | 1 | 2 min | 12,474 | 2460775 to 2460800 |
| K2 | ktwo249924395 | 1 | 29 min | 3,685 | 2457990 to 2458077 |

## K2-409 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| K2 | 44 | folded (SNR 13.4) | — | 0.01897 +0.00124 −0.00106 | 85.71 +2.89 −3.34 | 0.390 +0.234 −0.255 | 5.18 +0.44 −0.59 | 2.640 +0.162 −0.179 | 360 +49 −39 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 46 transits folded at one period: T0 2458034.17003 ± 0.00217, P 1.9085451 ± 0.000164 d, 361 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-409 b folded, K2](figures/K2-409_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-409 b subtracted; 12,401 points over 24.2383 d, white noise 3643 ppm; periods 0.5 to 11.643 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9522079 d | 612.1 | 2.51 | 5.376 | 19 | alias |
| 4.243448 d | 1294 | 2.63 | 5.332 | 4 | candidate |
| 0.6244221 d | 962.2 | 0.608 | 5.148 | 29 | candidate |
| 0.9373054 d | 656.6 | 1.98 | 5.142 | 19 | candidate |
| 4.536665 d | 1247 | 1.95 | 5.064 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-409 b subtracted; 3,546 points over 87.5503 d, white noise 145.1 ppm; periods 0.5 to 43.775 d; the periodogram's noise floor is SNR 4.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.25216 d | 2236 | 3.88 | 17.28 | 1 |  (1 transit with data) |
| 32.302 d | 1499 | 3.72 | 16.65 | 3 | residue (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 2, -7.1σ; another planet's transit or a gap's edge?)) |
| 39.97274 d | 1989 | 7.18 | 16.37 | 1 |  (1 transit with data; odd/even depths differ by 8.5σ (16 and 1981 ppm): an eclipsing binary at 79.9455 d?) |
| 25.92314 d | 2594 | 2.22 | 15.9 | 1 |  (1 transit with data) |
| 42.51067 d | 1415 | 6.69 | 15.07 | 2 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, -6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 8.0σ (521 and 2041 ppm): an eclipsing binary at 85.0213 d?) |

![Periodogram, K2](figures/residual_k2.svg)

