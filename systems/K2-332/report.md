# K2-332

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 330621494 | 4 | 2 min | 61,498 | 2459500 to 2460286 |
| K2 | ktwo211579112 | 2 | 29 min | 5,435 | 2457140 to 2458302 |

## K2-332 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 11.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 7 transits folded at one period: T0 2457723.01506 ± 0.00139, P 17.7061589 ± 0.0000733 d, 7280 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-332 b subtracted; 61,281 points over 785.176 d, white noise 46070 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.117846 d | 22190 | 0.423 | 6.767 | 20 | candidate |
| 6.313621 d | 26490 | 0.395 | 6.297 | 13 | candidate |
| 1.19152 d | 20140 | 0.115 | 6.101 | 72 | candidate |
| 7.352104 d | 23000 | 0.535 | 5.919 | 11 | candidate |
| 7.231858 d | 27590 | 0.381 | 5.915 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-332 b subtracted; 5,297 points over 1162.3 d, white noise 2072 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 7.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.09608 d | 41460 | 1.25 | 23.65 | 1 | residue (1 transit with data) |
| 67.59116 d | 37850 | 1.79 | 22.57 | 1 | residue (1 transit with data) |
| 73.9438 d | 34260 | 1.09 | 21.93 | 1 | residue (1 transit with data) |
| 69.32231 d | 34260 | 1.09 | 21.93 | 1 | residue (1 transit with data) |
| 65.24453 d | 34260 | 1.09 | 21.93 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

