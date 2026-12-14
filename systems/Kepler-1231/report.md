# Kepler-1231

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158792743 | 3 | 2 min | 48,419 | 2460480 to 2460559 |
| Kepler | kplr007107802 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1231 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 1.25) | — | — | — | — | — | — | — | not run |
| Kepler | 129 | folded (SNR 16.2) | — | 0.01291 +0.00046 −0.00043 | 89.27 +0.49 −0.71 | 0.238 +0.203 −0.158 | 18.73 +0.80 −1.33 | 4.140 +0.113 −0.098 | 167 +12 −11 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455689.24676 ± 0.00363, P 10.4172518 ± 0.0000899 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1231 b folded, Kepler](figures/Kepler-1231_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1231 b subtracted; 48,156 points over 79.3178 d, white noise 19600 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 1.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5399308 d | 8223 | 4.73 | 14 | 131 | threshold |
| 1.08022 d | 8829 | 4.31 | 9.768 | 66 | alias (secondary eclipse at phase 0.526, 88% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 1.619713 d | 8377 | 4.93 | 8.504 | 44 | alias (secondary eclipse at phase 0.359, 90% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 2.161177 d | 8459 | 4.94 | 7.438 | 32 | alias |
| 2.699854 d | 8602 | 4.62 | 6.385 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1231 b subtracted; 64,603 points over 1459.45 d, white noise 287.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.467473 d | 67.74 | 3.19 | 8.433 | 247 | threshold |
| 10.93509 d | 85.57 | 2.68 | 6.925 | 124 | alias |
| 16.40257 d | 84.22 | 3.62 | 6.56 | 85 | alias |
| 2.73376 d | 37.27 | 3 | 6.331 | 488 | alias (odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (7 and 71 ppm): an eclipsing binary at 5.4675 d?) |
| 1.809658 d | 56.15 | 0.694 | 5.665 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

