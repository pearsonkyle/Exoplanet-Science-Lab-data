# Kepler-823

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120315151 | 3 | 2 min | 50,993 | 2460313 to 2460533 |
| Kepler | kplr004135665 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-823 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 325 | folded (SNR 21.8) | — | 0.01567 +0.00046 −0.00046 | 84.41 +0.55 −0.52 | 0.731 +0.032 −0.039 | 7.50 +0.40 −0.35 | 3.010 +0.069 −0.067 | 246 +15 −14 | ok, 308 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 346 transits folded at one period: T0 2455693.14526 ± 0.00212, P 4.1681133 ± 0.000021 d, 215 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-823 b folded, Kepler](figures/Kepler-823_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-823 b subtracted; 50,686 points over 220.278 d, white noise 18280 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5174758 d | 934.5 | 4.15 | 5.693 | 140 | candidate |
| 17.68217 d | 9218 | 1.74 | 5.66 | 4 | candidate |
| 1.034799 d | 1415 | 3.23 | 5.399 | 71 | alias |
| 0.6549286 d | 3669 | 0.276 | 5.207 | 105 | candidate |
| 0.5256261 d | 2009 | 0.673 | 5.123 | 140 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-823 b subtracted; 64,566 points over 1459.45 d, white noise 345.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.069187 d | 75.41 | 0.309 | 5.347 | 0 |  (0 transits with data) |
| 9.757017 d | 120.7 | 1.02 | 5.263 | 8 | candidate |
| 1.578321 d | 61.48 | 0.556 | 4.798 | 0 |  (0 transits with data) |
| 0.5345939 d | 46.86 | 0.313 | 4.725 | 0 |  (0 transits with data) |
| 0.5462085 d | 46.86 | 0.31 | 4.649 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

