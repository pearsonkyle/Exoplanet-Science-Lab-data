# Kepler-923

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004932442 | 16 | 29 min, 59 s | 188,218 | 2454965 to 2456424 |

## Kepler-923 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 143 | folded (SNR 15.5) | — | 0.00969 +0.00033 −0.00033 | 89.00 +0.65 −0.74 | 0.210 +0.145 −0.137 | 11.92 +0.48 −0.41 | 4.359 +0.144 −0.171 | 94 +7 −6 | ok, 141 windows |

Kepler: too shallow to time transit by transit; all 155 transits folded at one period: T0 2455691.17631 ± 0.00375, P 6.9336648 ± 0.0000617 d, 93.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-923 b folded, Kepler](figures/Kepler-923_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-923 b subtracted; 187,550 points over 1459.46 d, white noise 187.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.100171 d | 49.78 | 0.714 | 6.148 | 47 | candidate |
| 3.610733 d | 65.05 | 0.548 | 5.292 | 27 | alias |
| 1.736015 d | 38.78 | 0.726 | 5.288 | 57 | alias |
| 6.055171 d | 42.88 | 2.01 | 5.203 | 158 | alias |
| 2.540998 d | 40.06 | 0.929 | 5.164 | 41 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

