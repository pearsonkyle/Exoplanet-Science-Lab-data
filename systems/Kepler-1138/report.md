# Kepler-1138

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405685914 | 2 | 2 min | 29,490 | 2460480 to 2460559 |
| Kepler | kplr010909127 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1138 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 325 | folded (SNR 18.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 359 transits folded at one period: T0 2455694.91448 ± 0.0013, P 3.1705995 ± 0.00000977 d, 275 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1138 b subtracted; 29,328 points over 79.3179 d, white noise 29290 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.655035 d | 13830 | 0.234 | 5.561 | 26 | candidate |
| 1.191279 d | 7518 | 0.533 | 5.347 | 36 | candidate |
| 0.5334178 d | 7250 | 0.248 | 5.126 | 75 | candidate |
| 3.861612 d | 11180 | 0.787 | 5.122 | 10 | candidate |
| 1.249251 d | 6109 | 0.78 | 5.082 | 33 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1138 b subtracted; 51,325 points over 1459.45 d, white noise 419 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.20819 d | 258.4 | 2.15 | 6.431 | 33 | candidate |
| 2.518367 d | 102.9 | 0.772 | 5.543 | 0 |  (0 transits with data) |
| 1.898963 d | 100.5 | 0.574 | 5.422 | 0 |  (0 transits with data) |
| 1.587804 d | 93.23 | 0.541 | 5.323 | 0 |  (0 transits with data) |
| 1.981638 d | 99.19 | 0.586 | 5.3 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

