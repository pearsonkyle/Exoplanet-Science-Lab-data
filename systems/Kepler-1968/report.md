# Kepler-1968

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009021075 | 14 | 29 min | 54,970 | 2455185 to 2456424 |

## Kepler-1968 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 158 | folded (SNR 9.19) | — | 0.01572 +0.00088 −0.00087 | 89.37 +0.41 −0.52 | 0.240 +0.195 −0.154 | 21.82 +1.05 −0.93 | 2.478 +0.125 −0.150 | 247 +28 −27 | ok, 150 windows |

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455803.08774 ± 0.00252, P 7.2809692 ± 0.0000514 d, 266 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1968 b folded, Kepler](figures/Kepler-1968_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1968 b subtracted; 54,803 points over 1238.54 d, white noise 649.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.61263 d | 581.3 | 2.67 | 6.072 | 12 | alias |
| 4.861814 d | 246.4 | 0.641 | 5.593 | 0 |  (0 transits with data) |
| 6.512346 d | 289 | 0.592 | 5.554 | 0 |  (0 transits with data) |
| 5.825895 d | 186.4 | 1.26 | 5.411 | 104 | candidate |
| 2.912966 d | 191.8 | 0.588 | 5.407 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

