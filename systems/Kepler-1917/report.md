# Kepler-1917

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270857590 | 1 | 2 min | 17,358 | 2460507 to 2460533 |
| Kepler | kplr008824737 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1917 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 101 | folded (SNR 14) | — | 0.01825 +0.00118 −0.00111 | 88.67 +0.61 −0.47 | 0.688 +0.109 −0.230 | 29.86 +6.42 −4.46 | 2.446 +0.140 −0.095 | 333 +44 −39 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455694.68473 ± 0.00205, P 12.9023587 ± 0.0000627 d, 285 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1917 b folded, Kepler](figures/Kepler-1917_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1917 b subtracted; 17,256 points over 26.5848 d, white noise 37290 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.63867 d | 28260 | 0.278 | 5.461 | 9 | candidate |
| 4.51008 d | 19250 | 0.811 | 4.739 | 5 | candidate |
| 9.000387 d | 14420 | 2.07 | 4.696 | 3 | candidate |
| 0.8676037 d | 11270 | 0.353 | 4.47 | 30 | candidate |
| 4.866154 d | 18950 | 0.917 | 4.433 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1917 b subtracted; 64,551 points over 1459.45 d, white noise 394.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.11929 d | 420.1 | 1.42 | 6.506 | 15 | candidate |
| 21.87974 d | 207.7 | 1.34 | 5.964 | 43 | candidate |
| 10.79951 d | 147.1 | 1.09 | 5.456 | 33 | candidate |
| 0.9212879 d | 100.1 | 0.2 | 5.388 | 0 |  (0 transits with data) |
| 4.89585 d | 106.9 | 0.917 | 5.347 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

