# Kepler-692

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005021899 | 12 | 29 min | 46,082 | 2455003 to 2456424 |

## Kepler-692 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 45 | folded (SNR 31.1) | — | 0.02934 +0.00065 −0.00066 | 89.65 +0.24 −0.24 | 0.233 +0.142 −0.158 | 37.57 +1.14 −1.60 | 4.437 +0.077 −0.075 | 861 +38 −38 | ok, 45 windows |

Kepler: too shallow to time transit by transit; all 52 transits folded at one period: T0 2455705.02641 ± 0.00371, P 21.8128689 ± 0.000198 d, 909 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-692 b folded, Kepler](figures/Kepler-692_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-692 b subtracted; 45,936 points over 1421.19 d, white noise 511.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.085894 d | 153.5 | 1.19 | 5.716 | 70 | candidate |
| 7.883317 d | 229.6 | 0.805 | 5.652 | 0 |  (0 transits with data) |
| 2.777719 d | 152.3 | 0.617 | 5.503 | 0 |  (0 transits with data) |
| 5.993535 d | 237.5 | 0.558 | 5.441 | 0 |  (0 transits with data) |
| 2.399638 d | 109 | 1.01 | 5.434 | 20 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

