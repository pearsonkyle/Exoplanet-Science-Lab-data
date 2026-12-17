# Kepler-556

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003847138 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-556 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 112 | folded (SNR 49.6) | — | 0.01932 +0.00025 −0.00027 | 89.78 +0.15 −0.21 | 0.084 +0.080 −0.058 | 22.21 +0.23 −0.32 | 4.089 +0.046 −0.036 | 373 +10 −10 | ok, 111 windows |

Kepler: too shallow to time transit by transit; all 123 transits folded at one period: T0 2455690.24723 ± 0.00362, P 11.7229062 ± 0.000101 d, 384 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-556 b folded, Kepler](figures/Kepler-556_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-556 b subtracted; 64,561 points over 1459.45 d, white noise 213.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.12657 d | 75.57 | 3.69 | 5.659 | 43 | candidate |
| 3.074471 d | 45.91 | 0.937 | 5.55 | 0 |  (0 transits with data) |
| 5.20522 d | 49.5 | 1.32 | 5.475 | 164 | alias |
| 6.946518 d | 62.19 | 1.1 | 5.408 | 43 | alias |
| 5.985893 d | 53.52 | 1.17 | 5.149 | 83 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

