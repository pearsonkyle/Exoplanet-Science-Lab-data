# Kepler-263

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr002165002 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-263 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 83 | folded (SNR 35.3) | — | 0.03263 +0.00238 −0.00199 | 88.42 +1.11 −0.95 | 0.658 +0.159 −0.402 | 24.00 +6.99 −5.43 | 4.178 +0.185 −0.144 | 1065 +161 −126 | ok, 83 windows |

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455691.57950 ± 0.0035, P 16.5680217 ± 0.000138 d, 931 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-263 b folded, Kepler](figures/Kepler-263_b_kepler_fold.svg)

## Kepler-263 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 31 | folded (SNR 14.3) | — | 0.03577 +0.01847 −0.00540 | 88.93 +0.53 −0.51 | 0.931 +0.062 −0.148 | 50.19 +34.29 −13.74 | 3.254 +0.292 −0.372 | 1279 +1663 −357 | ok, 31 windows |

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455694.40683 ± 0.0023, P 47.3325300 ± 0.000259 d, 773 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-263 c folded, Kepler](figures/Kepler-263_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-263 b, Kepler-263 c subtracted; 64,594 points over 1459.45 d, white noise 619 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.70101 d | 218.5 | 1.8 | 6.114 | 105 | candidate |
| 6.441012 d | 232.6 | 0.779 | 6.058 | 0 |  (0 transits with data) |
| 62.99937 d | 369.7 | 3.38 | 6.04 | 20 | candidate |
| 7.694656 d | 157.4 | 1.87 | 5.902 | 179 | candidate |
| 4.667412 d | 208.4 | 0.594 | 5.671 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

