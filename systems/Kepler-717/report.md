# Kepler-717

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007685981 | 15 | 29 min | 59,061 | 2455003 to 2456424 |

## Kepler-717 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 282 | folded (SNR 34) | — | 0.02045 +0.00067 −0.00070 | 84.66 +1.77 −1.29 | 0.568 +0.087 −0.150 | 6.14 +0.58 −0.48 | 4.689 +0.071 −0.068 | 418 +28 −28 | ok, 281 windows |

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455714.94036 ± 0.0037, P 4.4084168 ± 0.0000398 d, 398 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-717 b folded, Kepler](figures/Kepler-717_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-717 b subtracted; 58,864 points over 1421.2 d, white noise 500.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.11138 d | 127.1 | 1.1 | 5.646 | 83 | unstable |
| 21.60263 d | 159.3 | 3.25 | 5.543 | 62 | candidate |
| 2.002803 d | 148.5 | 0.355 | 5.461 | 0 |  (0 transits with data) |
| 3.585113 d | 143.7 | 0.616 | 5.14 | 0 |  (0 transits with data) |
| 0.7624404 d | 86.44 | 0.342 | 4.985 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

