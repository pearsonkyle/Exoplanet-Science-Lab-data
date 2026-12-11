# K2-248

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176869982 | 4 | 2 min, 3 min | 51,056 | 2459282 to 2460798 |
| K2 | ktwo228739306 | 1 | 29 min | 2,307 | 2457583 to 2457652 |

## K2-248 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| K2 | 7 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-248 b subtracted; 50,855 points over 1516.36 d, white noise 5227 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.28006 d | 938.4 | 0.747 | 5.882 | 65 | candidate |
| 3.210599 d | 2003 | 0.358 | 5.651 | 27 | candidate |
| 1.033417 d | 477.2 | 1.92 | 5.362 | 79 | candidate |
| 0.5834246 d | 560.6 | 0.801 | 5.337 | 139 | candidate |
| 2.560123 d | 1242 | 0.704 | 5.33 | 32 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-248 b subtracted; 2,218 points over 69.039 d, white noise 600.5 ppm; periods 0.5 to 28.648 d; the periodogram's noise floor is SNR 14.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.53503 d | 96430 | 0.749 | 61.18 | 0 | alias (0 transits with data) |
| 14.23237 d | 113400 | 0.57 | 61.18 | 0 | alias (0 transits with data) |
| 28.52696 d | 81210 | 2.48 | 54.32 | 1 | alias (1 transit with data; odd/even depths differ by 34.1σ (2218 and 81452 ppm): an eclipsing binary at 57.0539 d?) |
| 15.77809 d | 80190 | 2.75 | 53.4 | 1 | threshold (1 transit with data; odd/even depths differ by 34.3σ (80192 and 3087 ppm): an eclipsing binary at 31.5562 d?) |
| 16.84204 d | 58630 | 0.93 | 48.73 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

