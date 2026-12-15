# Kepler-1727

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122376998 | 2 | 2 min | 33,936 | 2460313 to 2460533 |
| Kepler | kplr003641726 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1727 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 46.3) | — | 0.02805 +0.00107 −0.00070 | 89.08 +0.62 −0.74 | 0.329 +0.206 −0.215 | 20.48 +1.09 −2.09 | 3.285 +0.055 −0.095 | 787 +61 −39 | ok, 142 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 161 transits folded at one period: T0 2455696.43320 ± 0.00265, P 9.0293189 ± 0.0000567 d, 846 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1727 b folded, Kepler](figures/Kepler-1727_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1727 b subtracted; 33,721 points over 220.276 d, white noise 31440 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.61369 d | 12070 | 0.869 | 5.759 | 10 | candidate |
| 2.651504 d | 11500 | 0.599 | 5.626 | 16 | alias |
| 1.838411 d | 7364 | 0.832 | 5.561 | 27 | candidate |
| 3.973839 d | 10450 | 0.812 | 5.45 | 13 | candidate |
| 2.69007 d | 9459 | 0.803 | 5.444 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1727 b subtracted; 64,585 points over 1459.45 d, white noise 490.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.68133 d | 327.2 | 3.25 | 6.138 | 16 | candidate |
| 5.577962 d | 215.2 | 0.453 | 5.921 | 0 |  (0 transits with data) |
| 4.375994 d | 113.6 | 1.02 | 5.228 | 33 | candidate |
| 7.426807 d | 150.5 | 0.914 | 5.061 | 0 |  (0 transits with data) |
| 1.394241 d | 83.89 | 0.546 | 5.047 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

