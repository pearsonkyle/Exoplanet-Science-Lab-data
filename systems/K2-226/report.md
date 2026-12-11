# K2-226

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176938958 | 4 | 30 min, 2 min | 41,534 | 2458572 to 2460798 |
| K2 | ktwo228736155 | 1 | 29 min | 2,297 | 2457583 to 2457652 |

## K2-226 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| K2 | 16 | not recovered (fold SNR 5.25) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.25; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-226 b subtracted; 41,365 points over 2226.59 d, white noise 2325 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.93178 d | 1159 | 3.18 | 7.388 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 48.87894 d | 1501 | 2.93 | 7.166 | 2 | untested (single event: one transit carries 78% of the SNR²) |
| 3.043385 d | 332.9 | 2.46 | 5.515 | 27 | alias |
| 1.523967 d | 366.6 | 1.07 | 5.305 | 39 | candidate |
| 8.790108 d | 656.7 | 1.91 | 5.151 | 8 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-226 b subtracted; 2,143 points over 69.039 d, white noise 186.8 ppm; periods 0.5 to 27.895 d; the periodogram's noise floor is SNR 7.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.47074 d | 6685 | 2.83 | 32.24 | 1 | alias (1 transit with data) |
| 24.87721 d | 6601 | 2.93 | 31.96 | 1 | threshold (1 transit with data; odd/even depths differ by 21.7σ (63 and 6627 ppm): an eclipsing binary at 49.7544 d?) |
| 26.79121 d | 6564 | 3 | 31.45 | 1 | alias (1 transit with data) |
| 23.93851 d | 6849 | 2.29 | 31.32 | 1 | alias (1 transit with data) |
| 12.69642 d | 7016 | 1.17 | 27.2 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

