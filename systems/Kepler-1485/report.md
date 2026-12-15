# Kepler-1485

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273690208 | 9 | 30 min, 10 min, 2 min | 86,910 | 2458683 to 2460559 |
| Kepler | kplr008644365 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1485 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 19.3) | — | 0.00994 +0.00028 −0.00026 | 89.48 +0.32 −0.32 | 0.231 +0.129 −0.141 | 25.35 +0.64 −0.88 | 5.883 +0.099 −0.111 | 99 +6 −5 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455689.34576 ± 0.00521, P 19.9159753 ± 0.000244 d, 95.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1485 b folded, Kepler](figures/Kepler-1485_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1485 b subtracted; 86,498 points over 1875.84 d, white noise 4566 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.17333 d | 132900 | 0.668 | 28.89 | 0 |  (0 transits with data) |
| 95.79492 d | 74150 | 0.327 | 22.74 | 0 | threshold (0 transits with data) |
| 97.7655 d | 67300 | 0.327 | 20.71 | 0 | threshold (0 transits with data) |
| 93.16374 d | 65670 | 0.297 | 20.15 | 0 | threshold (0 transits with data) |
| 82.73312 d | 36970 | 0.297 | 16.67 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1485 b subtracted; 65,042 points over 1470.42 d, white noise 126.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Listed: 10.54835 d (86.46 ppm, SNR 11.27, 83 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.54835 d | 86.46 | 1.32 | 11.27 | 83 | threshold |
| 21.09675 d | 94.48 | 1.36 | 8.684 | 44 | alias (secondary eclipse at phase 0.500, 80% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 31.6452 d | 94.68 | 1.56 | 7.718 | 42 | alias |
| 3.516144 d | 29.73 | 1.49 | 7.171 | 369 | alias |
| 5.274349 d | 39.06 | 1.24 | 7.016 | 130 | alias (odd/even depths differ by 6.5σ; odd/even depths differ by 7.6σ (83 and -2 ppm): an eclipsing binary at 10.5487 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

