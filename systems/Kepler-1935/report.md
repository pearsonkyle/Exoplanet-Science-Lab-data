# Kepler-1935

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184469205 | 1 | 2 min | 17,642 | 2460340 to 2460367 |
| Kepler | kplr004673628 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1935 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 268 | folded (SNR 22.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 297 transits folded at one period: T0 2455696.06921 ± 0.000772, P 3.9513822 ± 0.00000724 d, 308 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1935 b subtracted; 17,543 points over 27.6586 d, white noise 19530 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.86488 d | 16040 | 0.252 | 6.008 | 9 | candidate |
| 0.5455599 d | 6018 | 0.275 | 5.279 | 45 | candidate |
| 1.433582 d | 3612 | 1.96 | 5.056 | 17 | candidate |
| 0.6774286 d | 5219 | 0.418 | 5.046 | 36 | candidate |
| 1.633227 d | 8796 | 0.399 | 4.994 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1935 b subtracted; 51,619 points over 1459.45 d, white noise 270.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.54905 d | 83.5 | 0.471 | 5.416 | 0 |  (0 transits with data) |
| 2.756389 d | 66.99 | 0.714 | 5.232 | 0 |  (0 transits with data) |
| 2.116905 d | 46.12 | 1.09 | 5.054 | 109 | candidate |
| 2.036615 d | 49.83 | 0.862 | 4.936 | 0 |  (0 transits with data) |
| 1.099813 d | 46.86 | 0.486 | 4.784 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

