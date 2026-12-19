# Kepler-1372

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158843824 | 3 | 2 min | 47,396 | 2460480 to 2460559 |
| Kepler | kplr008681833 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1372 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | not recovered (fold SNR 4.58) | — | — | — | — | — | — | — | not run |
| Kepler | 1021 | folded (SNR 15.1) | — | 0.01084 +0.00047 −0.00040 | 85.91 +2.58 −2.11 | 0.336 +0.159 −0.207 | 4.73 +0.22 −0.23 | 2.022 +0.100 −0.108 | 117 +11 −8 | ok, 1016 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1092 transits folded at one period: T0 2455693.76260 ± 0.00171, P 1.3115511 ± 0.00000534 d, 114 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1372 b folded, Kepler](figures/Kepler-1372_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1372 b subtracted; 47,131 points over 79.318 d, white noise 30130 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.135248 d | 4010 | 3.99 | 8.4 | 61 | threshold |
| 0.5681742 d | 2944 | 3.36 | 7.907 | 118 | alias |
| 3.406736 d | 4805 | 4.44 | 6.346 | 21 | alias |
| 2.269925 d | 4037 | 4.23 | 6.193 | 30 | alias |
| 1.704445 d | 5679 | 1.37 | 5.715 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1372 b subtracted; 64,589 points over 1459.45 d, white noise 419.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.51849 d | 283.2 | 2.47 | 6.154 | 21 | alias |
| 6.155096 d | 70.63 | 3.25 | 5.619 | 221 | candidate |
| 1.790193 d | 88.2 | 0.588 | 5.469 | 0 |  (0 transits with data) |
| 0.9774135 d | 54.26 | 0.698 | 4.986 | 0 |  (0 transits with data) |
| 0.7101325 d | 58.6 | 0.434 | 4.975 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

