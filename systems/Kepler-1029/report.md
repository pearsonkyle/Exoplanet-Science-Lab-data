# Kepler-1029

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137409907 | 4 | 2 min | 72,887 | 2460313 to 2460559 |
| Kepler | kplr006205897 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1029 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 304 | folded (SNR 31.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 327 transits folded at one period: T0 2455695.88156 ± 0.00158, P 4.4177034 ± 0.0000166 d, 226 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1029 b subtracted; 72,509 points over 246.344 d, white noise 11270 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.395531 d | 3655 | 0.719 | 5.94 | 21 | candidate |
| 1.514142 d | 2615 | 0.429 | 5.855 | 66 | candidate |
| 0.5865802 d | 1666 | 0.407 | 5.809 | 169 | candidate |
| 0.9621435 d | 1840 | 0.475 | 5.482 | 106 | candidate |
| 13.98511 d | 4671 | 0.9 | 5.005 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1029 b subtracted; 64,583 points over 1459.45 d, white noise 217 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.0677 d | 117.7 | 2.72 | 5.826 | 26 | candidate |
| 4.955024 d | 57.8 | 1 | 5.613 | 14 | alias |
| 2.004932 d | 55.9 | 0.391 | 5.392 | 0 |  (0 transits with data) |
| 3.431103 d | 67.09 | 0.466 | 5.392 | 0 |  (0 transits with data) |
| 4.0013 d | 55.08 | 0.761 | 5.256 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

