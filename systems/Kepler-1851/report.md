# Kepler-1851

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352013607 | 2 | 2 min | 29,606 | 2460480 to 2460559 |
| Kepler | kplr009205907 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1851 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 113 | folded (SNR 18.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455690.58424 ± 0.000794, P 12.0229403 ± 0.0000227 d, 683 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1851 b subtracted; 29,442 points over 79.3177 d, white noise 40490 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.919565 d | 14720 | 1.22 | 5.222 | 7 | candidate |
| 8.551125 d | 26080 | 0.533 | 5.186 | 5 | candidate |
| 5.149849 d | 11980 | 1.39 | 4.926 | 8 | candidate |
| 5.9796 d | 13890 | 1.11 | 4.914 | 8 | alias |
| 2.0468 d | 14880 | 0.359 | 4.818 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1851 b subtracted; 64,572 points over 1459.45 d, white noise 464.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.722901 d | 160.9 | 0.625 | 5.75 | 0 |  (0 transits with data) |
| 2.530026 d | 91.98 | 0.866 | 5.322 | 0 |  (0 transits with data) |
| 1.669892 d | 105.2 | 0.438 | 5.301 | 0 |  (0 transits with data) |
| 0.802041 d | 112.5 | 0.171 | 5.208 | 0 |  (0 transits with data) |
| 5.284976 d | 150 | 0.649 | 5.181 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

