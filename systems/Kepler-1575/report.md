# Kepler-1575

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270699185 | 1 | 2 min | 17,086 | 2460507 to 2460533 |
| Kepler | kplr009285568 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1575 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 1.84) | — | — | — | — | — | — | — | not run |
| Kepler | 450 | folded (SNR 13.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 478 transits folded at one period: T0 2455805.43494 ± 0.00145, P 2.5531528 ± 0.0000104 d, 162 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1575 b subtracted; 16,987 points over 26.5848 d, white noise 41050 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9051592 d | 9977 | 7.52 | 4.607 | 28 | candidate |
| 3.572538 d | 23120 | 0.833 | 4.197 | 7 | candidate |
| 1.810029 d | 12580 | 4.71 | 3.933 | 14 |  |
| 1.740784 d | 17370 | 0.532 | 3.574 | 14 |  |
| 0.5807222 d | 12530 | 0.334 | 3.493 | 41 |  |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1575 b subtracted; 54,778 points over 1238.54 d, white noise 405.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.910882 d | 144.2 | 0.735 | 6.516 | 0 |  (0 transits with data) |
| 1.104479 d | 86.32 | 0.408 | 5.435 | 0 |  (0 transits with data) |
| 1.305044 d | 86.12 | 0.429 | 5.053 | 0 |  (0 transits with data) |
| 0.616361 d | 64.64 | 0.339 | 4.937 | 0 |  (0 transits with data) |
| 1.123996 d | 77.62 | 0.41 | 4.922 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

