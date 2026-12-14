# Kepler-1305

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009664142 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1305 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 79 | folded (SNR 10.4) | — | 0.01572 +0.00072 −0.00072 | 89.58 +0.30 −0.45 | 0.160 +0.163 −0.113 | 21.38 +1.44 −1.12 | 4.800 +0.316 −0.329 | 247 +23 −22 | ok, 79 windows |

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455692.49735 ± 0.00523, P 13.5630290 ± 0.000168 d, 225 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1305 b folded, Kepler](figures/Kepler-1305_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1305 b subtracted; 51,547 points over 1459.45 d, white noise 560.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.81687 d | 352.4 | 1.3 | 5.902 | 25 | candidate |
| 10.54166 d | 307.3 | 0.473 | 4.887 | 0 |  (0 transits with data) |
| 6.079344 d | 176 | 0.742 | 4.668 | 0 |  (0 transits with data) |
| 30.68204 d | 290.8 | 1.38 | 4.625 | 31 | candidate |
| 27.72271 d | 297.8 | 1.1 | 4.375 | 9 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

