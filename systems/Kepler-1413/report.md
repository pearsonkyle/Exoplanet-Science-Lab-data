# Kepler-1413

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009716391 | 14 | 29 min | 54,613 | 2455093 to 2456424 |

## Kepler-1413 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 85 | folded (SNR 10.6) | — | 0.01961 +0.00101 −0.00102 | 89.42 +0.37 −0.41 | 0.281 +0.186 −0.177 | 27.59 +1.29 −1.36 | 3.542 +0.154 −0.186 | 385 +41 −39 | ok, 84 windows |

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455752.62426 ± 0.00332, P 13.1828156 ± 0.000114 d, 383 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1413 b folded, Kepler](figures/Kepler-1413_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1413 b subtracted; 54,435 points over 1330.71 d, white noise 756.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.698522 d | 174.6 | 3.32 | 6.332 | 147 | candidate |
| 5.808089 d | 236.8 | 1.01 | 5.495 | 3 | alias |
| 3.849188 d | 162.9 | 1.44 | 5.477 | 260 | alias |
| 5.157407 d | 223.8 | 0.897 | 5.178 | 0 |  (0 transits with data) |
| 4.270158 d | 210.1 | 0.819 | 5.092 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

