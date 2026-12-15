# Kepler-1812

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170346516 | 3 | 2 min | 55,457 | 2460340 to 2460559 |
| Kepler | kplr005125347 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1812 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 16.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 203 transits folded at one period: T0 2455696.81918 ± 0.00147, P 7.1651661 ± 0.000025 d, 373 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1812 b subtracted; 55,225 points over 219.427 d, white noise 49610 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.106287 d | 18110 | 0.717 | 5.326 | 11 | residue |
| 1.347239 d | 5749 | 1.3 | 5.289 | 58 | candidate |
| 0.50212 d | 6582 | 0.359 | 5.138 | 152 | candidate |
| 4.705089 d | 11550 | 1.16 | 5.117 | 15 | candidate |
| 9.420217 d | 14180 | 1.19 | 4.886 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1812 b subtracted; 64,559 points over 1459.45 d, white noise 485.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.567109 d | 262.1 | 0.228 | 7.326 | 0 |  (0 transits with data) |
| 93.91727 d | 407.2 | 2.17 | 6.267 | 16 | candidate |
| 20.77528 d | 223.9 | 1.74 | 6.012 | 61 | candidate |
| 3.279954 d | 159.8 | 0.423 | 5.349 | 0 |  (0 transits with data) |
| 1.98576 d | 102.3 | 0.601 | 5.301 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

