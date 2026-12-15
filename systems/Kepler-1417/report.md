# Kepler-1417

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122707371 | 9 | 30 min, 10 min, 2 min | 88,370 | 2458683 to 2460559 |
| Kepler | kplr005445681 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1417 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.97) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 9.53) | — | 0.00795 +0.00047 −0.00048 | 88.62 +0.49 −0.40 | 0.488 +0.121 −0.163 | 20.30 +0.86 −1.01 | 6.822 +0.353 −0.561 | 63 +8 −7 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455688.01493 ± 0.00708, P 20.3502095 ± 0.000342 d, 59.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1417 b folded, Kepler](figures/Kepler-1417_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1417 b subtracted; 87,929 points over 1875.84 d, white noise 6982 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.34. Listed: 0.9956043 d (1764 ppm, SNR 11.21, 217 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9956043 d | 1764 | 1.19 | 11.21 | 217 | threshold (secondary eclipse at phase 0.508, 86% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 0.7467051 d | 1413 | 1.23 | 10.43 | 289 | threshold (odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (952 and 1868 ppm): an eclipsing binary at 1.4934 d?; secondary eclipse at phase 0.674, 88% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 1.493393 d | 2010 | 1.04 | 9.827 | 140 | threshold (secondary eclipse at phase 0.335, 82% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 1.991162 d | 1871 | 1.37 | 8.83 | 113 | alias (secondary eclipse at phase 0.253, 82% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 2.489025 d | 1945 | 1.48 | 8.561 | 93 | threshold |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1417 b subtracted; 64,571 points over 1459.45 d, white noise 165.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8608447 d | 36.86 | 0.263 | 5.735 | 0 |  (0 transits with data) |
| 5.011625 d | 43.34 | 1.05 | 5.576 | 32 | candidate |
| 9.678381 d | 73.92 | 0.708 | 5.528 | 0 |  (0 transits with data) |
| 10.03758 d | 56.39 | 1.17 | 5.522 | 56 | candidate |
| 7.318976 d | 44.36 | 1.41 | 5.452 | 154 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

