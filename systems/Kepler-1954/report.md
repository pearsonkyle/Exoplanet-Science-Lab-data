# Kepler-1954

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007703882 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1954 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 228 | folded (SNR 9.62) | — | 0.01379 +0.00086 −0.00084 | 87.28 +0.74 −0.58 | 0.628 +0.092 −0.137 | 13.32 +1.03 −0.95 | 2.701 +0.172 −0.195 | 190 +24 −23 | ok, 213 windows |

Kepler: too shallow to time transit by transit; all 246 transits folded at one period: T0 2455693.61715 ± 0.00246, P 5.8835339 ± 0.0000343 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1954 b folded, Kepler](figures/Kepler-1954_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1954 b subtracted; 64,572 points over 1459.45 d, white noise 539.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.371506 d | 195.5 | 0.547 | 5.959 | 0 |  (0 transits with data) |
| 5.429337 d | 193.9 | 0.587 | 5.448 | 0 |  (0 transits with data) |
| 1.899723 d | 118.2 | 0.518 | 5.339 | 0 |  (0 transits with data) |
| 3.456786 d | 150.1 | 0.594 | 5.322 | 0 |  (0 transits with data) |
| 3.840305 d | 208.9 | 0.32 | 5.282 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

