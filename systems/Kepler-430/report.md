# Kepler-430

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26748113 | 11 | 30 min, 10 min, 3 min, 2 min | 96,156 | 2458683 to 2460559 |
| Kepler | kplr011560897 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-430 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 18.3) | — | 0.01877 +0.00108 −0.00100 | 88.51 +0.08 −0.09 | 0.939 +0.008 −0.009 | 36.13 +1.76 −1.76 | 3.007 +0.109 −0.098 | 352 +42 −37 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455691.03529 ± 0.00234, P 35.9683047 ± 0.0002 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-430 b folded, Kepler](figures/Kepler-430_b_kepler_fold.svg)

## Kepler-430 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | folded (SNR 7.55) | — | 0.00945 +0.00056 −0.00057 | 89.83 +0.12 −0.15 | 0.228 +0.185 −0.152 | 75.44 +3.40 −3.18 | 10.912 +0.505 −0.610 | 89 +11 −11 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455645.86830 ± 0.0123, P 110.9838595 ± 0.00324 d, 91.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-430 c folded, Kepler](figures/Kepler-430_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-430 b, Kepler-430 c subtracted; 95,664 points over 1875.84 d, white noise 8468 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.21985 d | 13550 | 2.87 | 6.697 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 41.05757 d | 3166 | 6.4 | 6.473 | 6 | candidate |
| 97.69897 d | 16550 | 2.87 | 6.385 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 71.59289 d | 5777 | 3.38 | 6.372 | 4 | alias |
| 83.63719 d | 16390 | 2.87 | 6.329 | 2 | alias (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-430 b, Kepler-430 c subtracted; 64,542 points over 1459.45 d, white noise 165.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.008842 d | 46.04 | 0.867 | 5.976 | 0 |  (0 transits with data) |
| 15.35299 d | 38.7 | 4.08 | 5.653 | 90 | candidate |
| 4.702833 d | 40.39 | 1 | 5.221 | 11 | alias |
| 0.5753023 d | 17.96 | 0.6 | 5.142 | 0 |  (0 transits with data) |
| 2.416825 d | 25.47 | 1.25 | 5.106 | 282 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

