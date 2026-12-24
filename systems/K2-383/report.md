# K2-383

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 31244979 | 1 | 2 min | 15,065 | 2460803 to 2460828 |
| K2 | ktwo218668602 | 1 | 29 min | 3,187 | 2457302 to 2457383 |

## K2-383 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.06) | — | — | — | — | — | — | — | not run |
| K2 | 37 | folded (SNR 15.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.06; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 44 transits folded at one period: T0 2457341.27635 ± 0.00153, P 1.8658781 ± 0.000122 d, 330 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-383 b subtracted; 14,992 points over 25.1489 d, white noise 4678 ppm; periods 0.5 to 12.574 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.155065 d | 2640 | 0.416 | 5.28 | 9 | candidate |
| 1.622634 d | 2159 | 0.357 | 4.818 | 13 | candidate |
| 6.038864 d | 2697 | 0.739 | 4.805 | 4 | candidate |
| 1.51293 d | 2172 | 0.347 | 4.785 | 13 | candidate |
| 1.596957 d | 2467 | 0.288 | 4.73 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-383 b subtracted; 2,977 points over 81.1549 d, white noise 140.6 ppm; periods 0.5 to 40.577 d; the periodogram's noise floor is SNR 19.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.1863 d | 11880 | 0.776 | 82.19 | 0 | alias (0 transits with data) |
| 16.30688 d | 11550 | 0.986 | 82.19 | 0 | alias (0 transits with data) |
| 19.25116 d | 11670 | 0.885 | 82.19 | 0 | alias (0 transits with data) |
| 15.32951 d | 11700 | 0.889 | 82.18 | 0 | alias (0 transits with data) |
| 20.34006 d | 10410 | 1.46 | 79.25 | 1 | threshold (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
