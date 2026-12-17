# Kepler-844

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298836607 | 9 | 10 min, 3 min, 2 min | 83,552 | 2459391 to 2460559 |
| Kepler | kplr011129738 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-844 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 408 | folded (SNR 26.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 433 transits folded at one period: T0 2455695.14553 ± 0.00158, P 2.6130272 ± 0.00000982 d, 461 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-844 b subtracted; 83,138 points over 1168.56 d, white noise 26880 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.96071 d | 57360 | 1.24 | 6.812 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 64.64047 d | 57360 | 1.24 | 6.812 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 72.04434 d | 39470 | 2.24 | 6.736 | 2 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 5, 3.1σ; another planet's transit or a gap's edge?)) |
| 13.50338 d | 14180 | 0.735 | 5.581 | 15 | candidate |
| 19.81799 d | 17320 | 0.7 | 5.287 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-844 b subtracted; 51,328 points over 1459.45 d, white noise 596.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.884477 d | 198.8 | 1.65 | 8.167 | 219 | threshold |
| 9.768837 d | 297 | 1.13 | 7.196 | 42 | alias |
| 14.65342 d | 259.3 | 2.01 | 6.729 | 73 | alias |
| 31.27179 d | 404.5 | 1.53 | 6.155 | 31 | candidate |
| 1.62809 d | 121.8 | 0.81 | 6.04 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

