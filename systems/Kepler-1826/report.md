# Kepler-1826

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26749051 | 7 | 2 min, 3 min | 110,298 | 2459391 to 2460559 |
| Kepler | kplr011192235 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1826 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 108 | not recovered (fold SNR 3.65) | — | — | — | — | — | — | — | not run |
| Kepler | 818 | folded (SNR 29.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 888 transits folded at one period: T0 2455694.31023 ± 0.000993, P 1.6153496 ± 0.00000381 d, 382 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1826 b subtracted; 109,855 points over 1168.55 d, white noise 30330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.72926 d | 23680 | 1.18 | 6.592 | 3 | candidate |
| 36.24351 d | 15440 | 1.08 | 5.957 | 6 | candidate |
| 8.825106 d | 7909 | 0.912 | 5.674 | 22 | candidate |
| 8.292417 d | 5914 | 1.78 | 5.587 | 20 | candidate |
| 9.169751 d | 7799 | 0.85 | 4.992 | 19 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1826 b subtracted; 64,577 points over 1459.45 d, white noise 485.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5114975 d | 150.9 | 0.085 | 5.658 | 0 |  (0 transits with data) |
| 23.03801 d | 128.2 | 4.61 | 5.527 | 60 | candidate |
| 3.742014 d | 106.4 | 1.16 | 5.446 | 128 | candidate |
| 6.126114 d | 80.47 | 3.22 | 5.435 | 216 | candidate |
| 2.231155 d | 89.93 | 0.938 | 5.293 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

