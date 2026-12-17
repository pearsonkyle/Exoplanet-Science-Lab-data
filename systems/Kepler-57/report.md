# Kepler-57

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270615136 | 4 | 2 min | 73,675 | 2460313 to 2460559 |
| Kepler | kplr008564587 | 30 | 29 min, 59 s | 969,928 | 2454965 to 2456424 |

## Kepler-57 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.09) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | folded (SNR 47.8) | — | 0.03510 +0.00134 −0.00171 | 86.50 +0.17 −0.15 | 0.939 +0.007 −0.010 | 15.39 +0.65 −0.50 | 1.244 +0.037 −0.032 | 1232 +96 −117 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 226 transits folded at one period: T0 2455693.45568 ± 0.0009, P 5.7293331 ± 0.0000122 d, 738 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-57 b folded, Kepler](figures/Kepler-57_b_kepler_fold.svg)

## Kepler-57 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 24.1) | — | 0.02203 +0.00095 −0.00081 | 88.17 +0.13 −0.14 | 0.806 +0.030 −0.028 | 25.18 +1.01 −1.04 | 2.220 +0.085 −0.107 | 485 +43 −35 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455698.36571 ± 0.00148, P 11.6090440 ± 0.0000409 d, 412 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-57 c folded, Kepler](figures/Kepler-57_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-57 b, Kepler-57 c subtracted; 73,304 points over 246.344 d, white noise 18610 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5907668 d | 1744 | 1.56 | 7.222 | 177 | threshold |
| 4.534212 d | 7585 | 0.464 | 6.342 | 24 | candidate |
| 1.377051 d | 2701 | 1.12 | 6.177 | 75 | candidate |
| 0.9856351 d | 2161 | 1.24 | 6.107 | 104 | candidate |
| 14.58826 d | 13390 | 0.514 | 5.843 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-57 b, Kepler-57 c subtracted; 967,324 points over 1459.46 d, white noise 1318 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.80028 d | 134.8 | 1.92 | 5.984 | 53 | alias (inconsistent depths: χ²/dof 2.1) |
| 1.513525 d | 68.81 | 0.46 | 5.886 | 424 | candidate |
| 0.6122611 d | 48.36 | 0.339 | 5.627 | 1049 | alias (inconsistent depths: χ²/dof 1.3) |
| 1.224164 d | 59.65 | 0.437 | 5.574 | 529 | candidate (inconsistent depths: χ²/dof 1.3) |
| 4.245512 d | 75.56 | 0.926 | 5.473 | 152 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

