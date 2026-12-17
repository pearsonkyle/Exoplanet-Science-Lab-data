# Kepler-1881

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008758204 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1881 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | folded (SNR 9.12) | — | 0.02384 +0.00154 −0.00149 | 89.77 +0.08 −0.06 | 0.547 +0.104 −0.168 | 133.92 +10.66 −9.30 | 7.910 +0.364 −0.472 | 568 +76 −69 | ok, 9 windows |

Kepler: too shallow to time transit by transit; all 9 transits folded at one period: T0 2455697.49793 ± 0.00863, P 159.3886479 ± 0.00327 d, 523 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1881 b folded, Kepler](figures/Kepler-1881_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1881 b subtracted; 64,561 points over 1459.45 d, white noise 588.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.968014 d | 164.7 | 0.967 | 5.688 | 0 |  (0 transits with data) |
| 4.091271 d | 238 | 0.373 | 5.619 | 0 |  (0 transits with data) |
| 13.80572 d | 164.2 | 2.62 | 5.565 | 97 | candidate |
| 9.936031 d | 216.5 | 1.08 | 5.539 | 24 | alias |
| 2.599967 d | 145.7 | 0.587 | 5.391 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

