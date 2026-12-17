# Kepler-928

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006198999 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-928 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 347 | folded (SNR 28.1) | — | 0.01860 +0.00051 −0.00056 | 89.30 +0.48 −0.56 | 0.162 +0.128 −0.107 | 13.40 +0.36 −0.41 | 2.237 +0.064 −0.050 | 346 +19 −21 | ok, 158 windows |

Kepler: too shallow to time transit by transit; all 367 transits folded at one period: T0 2455693.05900 ± 0.0018, P 3.9324596 ± 0.0000168 d, 355 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-928 b folded, Kepler](figures/Kepler-928_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-928 b subtracted; 64,567 points over 1459.45 d, white noise 427.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.829087 d | 209.2 | 0.892 | 6.489 | 0 |  (0 transits with data) |
| 1.70024 d | 74.91 | 0.788 | 5.491 | 0 |  (0 transits with data) |
| 3.417934 d | 143.2 | 0.422 | 5.354 | 0 |  (0 transits with data) |
| 1.103661 d | 78.22 | 0.432 | 5.219 | 0 |  (0 transits with data) |
| 0.9319153 d | 74.08 | 0.392 | 5.155 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

