# Kepler-925

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005269467 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-925 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 41 | folded (SNR 18.5) | — | 0.02703 +0.00098 −0.00089 | 89.38 +0.08 −0.07 | 0.635 +0.050 −0.058 | 58.33 +2.59 −2.46 | 3.576 +0.117 −0.113 | 730 +54 −47 | ok, 40 windows |

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455681.73872 ± 0.00302, P 33.8679446 ± 0.000243 d, 659 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-925 b folded, Kepler](figures/Kepler-925_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-925 b subtracted; 64,578 points over 1459.45 d, white noise 523.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.13833 d | 193 | 1.44 | 5.578 | 85 | candidate |
| 3.939049 d | 133.5 | 0.885 | 5.56 | 0 |  (0 transits with data) |
| 13.81194 d | 247.4 | 0.856 | 5.401 | 0 |  (0 transits with data) |
| 0.8355305 d | 104.3 | 0.284 | 5.327 | 0 |  (0 transits with data) |
| 2.260656 d | 125.7 | 0.509 | 5.249 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

