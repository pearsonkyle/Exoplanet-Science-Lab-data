# Kepler-1768

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239236731 | 9 | 30 min, 10 min, 2 min | 85,171 | 2458683 to 2460559 |
| Kepler | kplr008651389 | 16 | 29 min | 63,175 | 2455003 to 2456424 |

## Kepler-1768 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 22.5) | — | 0.01718 +0.00092 −0.00094 | 87.83 +0.18 −0.20 | 0.885 +0.020 −0.027 | 23.39 +1.50 −1.57 | 2.488 +0.140 −0.119 | 295 +33 −32 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455706.10536 ± 0.00175, P 15.1359092 ± 0.0000645 d, 241 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1768 b folded, Kepler](figures/Kepler-1768_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1768 b subtracted; 84,745 points over 1875.84 d, white noise 5741 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.93. Listed: 95.30827 d (41080 ppm, SNR 13.19, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.59083 d | 170100 | 0.402 | 27.32 | 0 | alias (0 transits with data) |
| 51.1167 d | 150800 | 0.402 | 27.32 | 0 |  (0 transits with data) |
| 92.73738 d | 167800 | 0.48 | 27.28 | 0 | alias (0 transits with data) |
| 61.82492 d | 167800 | 0.48 | 27.28 | 0 | alias (0 transits with data) |
| 79.53308 d | 138800 | 0.488 | 27.26 | 0 | threshold (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1768 b subtracted; 62,951 points over 1421.19 d, white noise 154 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.66332 d | 60.54 | 1.87 | 5.783 | 97 | alias |
| 10.52536 d | 39.41 | 3.43 | 5.467 | 122 | candidate |
| 12.5269 d | 53.36 | 1.82 | 5.216 | 105 | candidate |
| 2.867891 d | 18.63 | 3.54 | 5.068 | 455 | candidate |
| 2.516796 d | 30.8 | 0.894 | 5.004 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

