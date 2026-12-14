# Kepler-1145

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271539239 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007457296 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1145 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 341 | folded (SNR 20.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 363 transits folded at one period: T0 2455694.29051 ± 0.00153, P 3.9707420 ± 0.0000145 d, 276 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1145 b subtracted; 36,400 points over 52.6539 d, white noise 39500 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.273114 d | 20980 | 0.633 | 5.372 | 7 | candidate |
| 1.646136 d | 11020 | 0.486 | 5.278 | 32 | candidate |
| 1.355287 d | 18790 | 0.129 | 5.068 | 38 | candidate |
| 0.6057783 d | 7165 | 0.403 | 5.059 | 84 | candidate |
| 4.388485 d | 11700 | 0.996 | 4.913 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1145 b subtracted; 64,562 points over 1459.45 d, white noise 415.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.89907 d | 298.2 | 1.58 | 5.75 | 27 | candidate |
| 2.640072 d | 100.5 | 0.626 | 5.355 | 0 |  (0 transits with data) |
| 1.612093 d | 115.1 | 0.28 | 5.256 | 0 |  (0 transits with data) |
| 1.516765 d | 86.95 | 0.423 | 5.076 | 0 |  (0 transits with data) |
| 3.402084 d | 97.9 | 0.724 | 4.974 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

