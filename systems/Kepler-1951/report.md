# Kepler-1951

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005095082 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1951 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 65 | folded (SNR 8.95) | — | 0.00843 +0.00049 −0.00052 | 87.49 +0.38 −0.30 | 0.652 +0.051 −0.077 | 14.87 +0.74 −0.66 | 8.133 +0.501 −0.295 | 71 +8 −8 | ok, 64 windows |

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455701.67357 ± 0.00958, P 20.6579443 ± 0.00047 d, 60 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1951 b folded, Kepler](figures/Kepler-1951_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1951 b subtracted; 64,591 points over 1459.45 d, white noise 194.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.067445 d | 75.68 | 0.968 | 6.247 | 0 |  (0 transits with data) |
| 1.285889 d | 30.8 | 0.86 | 5.999 | 0 |  (0 transits with data) |
| 6.060428 d | 33.45 | 2.96 | 5.556 | 221 | candidate |
| 5.9421 d | 50.27 | 1.3 | 5.556 | 146 | candidate |
| 1.387314 d | 33.25 | 0.684 | 5.547 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

