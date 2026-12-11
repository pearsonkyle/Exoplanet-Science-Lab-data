# K2-186

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 203228393 | 5 | 2 min, 3 min | 64,153 | 2459500 to 2461063 |
| K2 | ktwo211906650 | 1 | 29 min | 3,192 | 2457140 to 2457214 |

## K2-186 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 1 | 8.76 | 0.02968 +0.00088 −0.00089 | 89.79 +0.14 −0.23 | 0.188 +0.191 −0.127 | 50.38 +2.60 −2.46 | 6.278 +0.334 −0.386 | 881 +53 −52 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-186 b folded, K2](figures/K2-186_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-186 b subtracted; 63,904 points over 1562.58 d, white noise 2941 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.21938 d | 1144 | 3.73 | 6.175 | 3 | candidate |
| 5.745754 d | 1015 | 0.793 | 5.89 | 16 | candidate |
| 1.569015 d | 729.1 | 0.404 | 5.849 | 60 | candidate |
| 2.244361 d | 499.5 | 1.26 | 5.821 | 41 | candidate |
| 26.24788 d | 1199 | 4.14 | 5.671 | 4 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-186 b subtracted; 3,078 points over 74.1674 d, white noise 104.4 ppm; periods 0.5 to 37.084 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.63652 d | 2629 | 2.33 | 21.68 | 1 | alias (1 transit with data) |
| 35.0333 d | 2351 | 2.9 | 21.63 | 1 |  (1 transit with data) |
| 36.05757 d | 2291 | 2.92 | 21.55 | 1 |  (1 transit with data; odd/even depths differ by 13.5σ (80 and 2336 ppm): an eclipsing binary at 72.1151 d?) |
| 37.01203 d | 2495 | 2.32 | 21.52 | 1 |  (1 transit with data) |
| 31.09445 d | 2286 | 3.03 | 21.44 | 1 |  (1 transit with data; odd/even depths differ by 12.7σ (140 and 2310 ppm): an eclipsing binary at 62.1889 d?) |

![Periodogram, K2](figures/residual_k2.svg)

