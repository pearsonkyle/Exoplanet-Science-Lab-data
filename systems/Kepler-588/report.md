# Kepler-588

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164723136 | 3 | 2 min | 46,274 | 2460480 to 2460559 |
| Kepler | kplr010454313 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-588 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 318 | folded (SNR 75.6) | — | 0.02397 +0.00052 −0.00053 | 85.86 +0.58 −0.55 | 0.615 +0.049 −0.059 | 8.52 +0.43 −0.43 | 3.115 +0.033 −0.036 | 574 +25 −25 | ok, 309 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 342 transits folded at one period: T0 2455694.82504 ± 0.00245, P 4.2216289 ± 0.0000246 d, 574 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-588 b folded, Kepler](figures/Kepler-588_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-588 b subtracted; 46,022 points over 79.3177 d, white noise 16040 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.35924 d | 4381 | 5.46 | 6.169 | 4 | alias (one transit deviates (epoch 1, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (1303 and 7575 ppm): an eclipsing binary at 42.7185 d?) |
| 10.6795 d | 3516 | 5.77 | 5.949 | 6 | alias (one transit deviates (epoch 4, 2.7σ; another planet's transit or a gap's edge?)) |
| 5.978364 d | 2585 | 4.76 | 5.786 | 13 | candidate |
| 2.98931 d | 5049 | 0.609 | 5.767 | 24 | alias |
| 8.527642 d | 2636 | 6.69 | 5.623 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-588 b subtracted; 64,565 points over 1459.45 d, white noise 282 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.12874 d | 151.8 | 1.56 | 6.236 | 53 | candidate |
| 0.8748319 d | 48.51 | 0.372 | 5.135 | 0 |  (0 transits with data) |
| 2.199702 d | 53.79 | 0.695 | 4.896 | 0 |  (0 transits with data) |
| 3.026045 d | 55.9 | 0.839 | 4.758 | 0 |  (0 transits with data) |
| 2.255841 d | 45.82 | 0.863 | 4.593 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

