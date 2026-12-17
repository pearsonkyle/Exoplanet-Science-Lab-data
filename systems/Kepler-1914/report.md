# Kepler-1914

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003544640 | 14 | 29 min | 54,968 | 2455185 to 2456424 |

## Kepler-1914 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 38 | folded (SNR 10.7) | — | 0.02415 +0.00113 −0.00123 | 88.95 +0.17 −0.16 | 0.729 +0.053 −0.072 | 39.59 +3.45 −2.94 | 4.287 +0.158 −0.175 | 583 +56 −58 | ok, 38 windows |

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455808.49467 ± 0.00407, P 30.8278957 ± 0.000351 d, 459 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1914 b folded, Kepler](figures/Kepler-1914_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1914 b subtracted; 54,809 points over 1238.54 d, white noise 654.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.117335 d | 204.2 | 1.61 | 5.761 | 136 | candidate |
| 14.98562 d | 361.1 | 0.975 | 5.745 | 0 |  (0 transits with data) |
| 5.928081 d | 249.8 | 0.717 | 5.516 | 0 |  (0 transits with data) |
| 5.415422 d | 224.8 | 0.754 | 5.358 | 0 |  (0 transits with data) |
| 6.956104 d | 202.2 | 1.19 | 5.341 | 65 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

