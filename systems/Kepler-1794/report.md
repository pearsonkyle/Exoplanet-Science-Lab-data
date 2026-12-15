# Kepler-1794

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009307509 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1794 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 137 | folded (SNR 20) | — | 0.02064 +0.00061 −0.00069 | 89.58 +0.30 −0.36 | 0.187 +0.148 −0.130 | 25.04 +0.79 −0.79 | 2.965 +0.078 −0.089 | 426 +25 −28 | ok, 136 windows |

Kepler: too shallow to time transit by transit; all 148 transits folded at one period: T0 2455694.61261 ± 0.00253, P 9.7628785 ± 0.0000586 d, 436 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1794 b folded, Kepler](figures/Kepler-1794_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1794 b subtracted; 64,602 points over 1459.41 d, white noise 572.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.203242 d | 199.2 | 0.644 | 5.92 | 0 |  (0 transits with data) |
| 6.310088 d | 171.1 | 0.883 | 5.407 | 0 |  (0 transits with data) |
| 1.096788 d | 101 | 0.418 | 5.249 | 0 |  (0 transits with data) |
| 17.68305 d | 213.8 | 1.4 | 5.216 | 65 | candidate |
| 6.454478 d | 176.4 | 0.752 | 5.049 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

