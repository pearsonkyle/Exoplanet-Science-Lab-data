# Kepler-1250

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158559861 | 2 | 2 min | 29,910 | 2460480 to 2460559 |
| Kepler | kplr009395719 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1250 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 504 | folded (SNR 20.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 551 transits folded at one period: T0 2455694.94534 ± 0.0013, P 2.6075497 ± 0.00000807 d, 286 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1250 b subtracted; 29,734 points over 79.3179 d, white noise 42370 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.694929 d | 18280 | 0.69 | 5.798 | 10 | candidate |
| 1.629631 d | 15390 | 0.308 | 5.297 | 27 | candidate |
| 2.34753 d | 12490 | 0.593 | 5.053 | 19 | alias |
| 2.134256 d | 12220 | 0.571 | 4.896 | 19 | candidate |
| 1.450599 d | 4098 | 2.94 | 4.816 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1250 b subtracted; 64,560 points over 1459.45 d, white noise 485 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.580959 d | 96.02 | 0.515 | 5.246 | 0 |  (0 transits with data) |
| 2.265961 d | 87.62 | 0.851 | 5.126 | 0 |  (0 transits with data) |
| 1.701369 d | 79.52 | 0.776 | 5.108 | 0 |  (0 transits with data) |
| 1.08514 d | 79.01 | 0.502 | 5.097 | 0 |  (0 transits with data) |
| 0.6928644 d | 72.9 | 0.363 | 5.005 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

