# Kepler-1092

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273378026 | 4 | 2 min | 68,912 | 2460313 to 2460559 |
| Kepler | kplr010158729 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1092 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | folded (SNR 13.7) | — | 0.01752 +0.00092 −0.00085 | 89.52 +0.29 −0.22 | 0.575 +0.140 −0.304 | 68.41 +11.06 −9.67 | 5.512 +0.143 −0.150 | 307 +33 −29 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455673.88366 ± 0.00492, P 58.6010732 ± 0.000684 d, 282 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1092 b folded, Kepler](figures/Kepler-1092_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1092 b subtracted; 68,529 points over 246.344 d, white noise 21870 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.39487 d | 19660 | 1.14 | 6.111 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 37.1159 d | 19350 | 1.14 | 6.06 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 31.08558 d | 17040 | 1.62 | 6.041 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 53.28507 d | 12320 | 2.09 | 5.628 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 42.62805 d | 12280 | 2.09 | 5.61 | 2 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1092 b subtracted; 51,563 points over 1459.45 d, white noise 272 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.44579 d | 222.9 | 1.01 | 5.577 | 1 |  (1 transit with data) |
| 33.66295 d | 200.5 | 0.951 | 5.375 | 0 |  (0 transits with data) |
| 1.49528 d | 45.78 | 0.829 | 5.237 | 0 |  (0 transits with data) |
| 6.043634 d | 85.07 | 0.98 | 5.213 | 0 |  (0 transits with data) |
| 52.87388 d | 166.5 | 1.71 | 5.005 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

