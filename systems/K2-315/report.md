# K2-315

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 70298662 | 1 | 2 min | 12,507 | 2460775 to 2460800 |
| K2 | ktwo249631677 | 1 | 29 min | 3,819 | 2457990 to 2458077 |

## K2-315 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| K2 | 5 | not recovered (fold SNR 4.72) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.72; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-315 b subtracted; 12,435 points over 24.2425 d, white noise 22260 ppm; periods 0.5 to 11.645 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.5917 d | 24040 | 0.202 | 5.657 | 6 | candidate |
| 1.274109 d | 13210 | 0.251 | 5.31 | 14 | candidate |
| 2.195059 d | 23480 | 0.134 | 5.208 | 8 | candidate |
| 1.36145 d | 14290 | 0.235 | 5.166 | 12 | candidate |
| 0.7644258 d | 14090 | 0.125 | 5.125 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-315 b subtracted; 3,738 points over 87.2438 d, white noise 1580 ppm; periods 0.5 to 43.622 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.50363 d | 8884 | 2.63 | 10.61 | 1 |  (1 transit with data) |
| 37.4403 d | 5071 | 3.55 | 9.661 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |
| 4.372948 d | 13170 | 0.185 | 7.727 | 0 |  (0 transits with data) |
| 4.310514 d | 12120 | 0.157 | 7.7 | 0 |  (0 transits with data) |
| 5.318509 d | 6007 | 0.275 | 7.379 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

