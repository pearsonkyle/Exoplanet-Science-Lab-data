# Kepler-1112

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272841734 | 2 | 2 min | 35,056 | 2460340 to 2460559 |
| Kepler | kplr010549023 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1112 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.63) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 20.5) | — | 0.01783 +0.00122 −0.00087 | 88.16 +1.16 −1.33 | 0.620 +0.188 −0.341 | 19.39 +4.14 −4.77 | 4.589 +0.160 −0.112 | 318 +45 −30 | ok, 72 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 83 transits folded at one period: T0 2455692.57055 ± 0.00391, P 14.3627954 ± 0.000133 d, 288 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1112 b folded, Kepler](figures/Kepler-1112_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1112 b subtracted; 34,880 points over 219.426 d, white noise 21630 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6738807 d | 2296 | 1.35 | 5.698 | 73 | candidate |
| 1.424135 d | 3655 | 1.04 | 5.497 | 35 | candidate |
| 12.5591 d | 6544 | 2.32 | 5.336 | 5 | candidate |
| 13.4517 d | 9591 | 1.66 | 5.133 | 3 | unstable |
| 7.111975 d | 6607 | 1.22 | 5.114 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1112 b subtracted; 51,566 points over 1459.45 d, white noise 266.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.277395 d | 22.76 | 9.89 | 8.022 | 856 | threshold |
| 3.832193 d | 30.6 | 10.1 | 6.304 | 290 | alias |
| 2.554899 d | 23.04 | 10.4 | 5.9 | 429 | alias |
| 3.917562 d | 72.93 | 1 | 5.352 | 12 | candidate |
| 17.88041 d | 130.4 | 1.3 | 5.159 | 49 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

