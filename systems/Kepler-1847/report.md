# Kepler-1847

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008379705 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1847 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 118 | folded (SNR 12.4) | — | 0.01907 +0.00108 −0.00092 | 87.73 +0.37 −0.35 | 0.751 +0.054 −0.074 | 18.92 +1.78 −1.58 | 3.077 +0.181 −0.120 | 364 +42 −34 | ok, 112 windows |

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455695.00712 ± 0.00216, P 11.1296033 ± 0.0000572 d, 322 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1847 b folded, Kepler](figures/Kepler-1847_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1847 b subtracted; 64,573 points over 1459.45 d, white noise 561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.35565 d | 362.2 | 2.45 | 5.946 | 21 | candidate |
| 10.07101 d | 243.6 | 0.784 | 5.69 | 0 |  (0 transits with data) |
| 4.498919 d | 199.4 | 0.55 | 5.683 | 0 |  (0 transits with data) |
| 5.714583 d | 170 | 0.911 | 5.611 | 0 |  (0 transits with data) |
| 2.90473 d | 144.5 | 0.617 | 5.512 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

