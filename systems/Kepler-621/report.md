# Kepler-621

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122706051 | 3 | 2 min | 54,237 | 2460313 to 2460559 |
| Kepler | kplr004832837 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-621 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 508 | folded (SNR 93.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 547 transits folded at one period: T0 2455693.91403 ± 0.00151, P 2.6281192 ± 0.00000945 d, 812 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-621 b subtracted; 53,968 points over 246.344 d, white noise 18800 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.229881 d | 11120 | 0.443 | 5.853 | 13 | candidate |
| 1.115252 d | 4760 | 0.423 | 5.556 | 66 | alias |
| 1.492768 d | 6915 | 0.254 | 5.375 | 49 | candidate |
| 29.32479 d | 13590 | 1.04 | 5.235 | 3 | candidate |
| 3.523336 d | 6678 | 0.517 | 4.916 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-621 b subtracted; 64,548 points over 1459.45 d, white noise 307.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Listed: 5.065482 d (105.4 ppm, SNR 10.37, 268 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.065482 d | 105.4 | 2.18 | 10.37 | 268 | threshold |
| 10.13093 d | 107.4 | 2.16 | 7.587 | 140 | alias |
| 25.32725 d | 166.5 | 2.2 | 7.486 | 55 | alias |
| 15.19646 d | 127.5 | 2.1 | 7.264 | 94 | alias |
| 89.40908 d | 268.9 | 2.62 | 7.211 | 16 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

