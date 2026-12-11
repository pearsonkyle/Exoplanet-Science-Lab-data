# K2-48

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 397022282 | 3 | 2 min | 47,608 | 2459526 to 2460286 |
| K2 | ktwo201677835 | 1 | 29 min | 3,477 | 2456810 to 2456890 |

## K2-48 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| K2 | 3 | not recovered (fold SNR 5.9) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.9; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-48 b subtracted; 47,433 points over 759.03 d, white noise 10260 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.353099 d | 3782 | 0.372 | 5.647 | 29 | candidate |
| 5.966818 d | 3041 | 1.42 | 5.616 | 11 | candidate |
| 7.360545 d | 2647 | 1.66 | 5.558 | 12 | candidate |
| 1.351056 d | 2246 | 0.58 | 5.526 | 51 | candidate |
| 18.17134 d | 4649 | 1.64 | 5.45 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-48 b subtracted; 3,425 points over 79.9293 d, white noise 742.2 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.9519 d | 838.2 | 0.746 | 7.146 | 0 |  (0 transits with data) |
| 12.27056 d | 1702 | 0.834 | 7.023 | 0 |  (0 transits with data) |
| 23.87887 d | 1242 | 4.16 | 7.017 | 3 | candidate |
| 7.77024 d | 2039 | 0.652 | 6.997 | 0 |  (0 transits with data) |
| 0.6504552 d | 501.6 | 0.592 | 6.778 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

