# Kepler-1557

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009956082 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1557 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 356 | folded (SNR 12.4) | — | 0.01188 +0.00056 −0.00056 | 86.22 +0.77 −0.69 | 0.618 +0.071 −0.094 | 9.40 +0.64 −0.59 | 2.456 +0.088 −0.112 | 141 +14 −13 | ok, 321 windows |

Kepler: too shallow to time transit by transit; all 385 transits folded at one period: T0 2455693.32298 ± 0.00201, P 3.7403008 ± 0.0000179 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1557 b folded, Kepler](figures/Kepler-1557_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1557 b subtracted; 64,557 points over 1459.45 d, white noise 376.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.174237 d | 98.04 | 2.07 | 5.985 | 163 | candidate |
| 5.475418 d | 91.89 | 1.31 | 5.48 | 157 | candidate |
| 2.724804 d | 66.51 | 1.2 | 5.404 | 217 | candidate |
| 3.316675 d | 78.38 | 0.831 | 4.756 | 0 |  (0 transits with data) |
| 2.293992 d | 55.82 | 1.07 | 4.638 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

