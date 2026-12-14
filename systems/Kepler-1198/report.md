# Kepler-1198

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158843826 | 3 | 2 min | 47,416 | 2460480 to 2460559 |
| Kepler | kplr008681734 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1198 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 171 | folded (SNR 19) | — | 0.01529 +0.00072 −0.00071 | 88.06 +0.62 −0.45 | 0.614 +0.086 −0.159 | 18.15 +1.83 −1.49 | 2.609 +0.154 −0.118 | 234 +23 −21 | ok, 157 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455693.01184 ± 0.00213, P 7.6847850 ± 0.0000389 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1198 b folded, Kepler](figures/Kepler-1198_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1198 b subtracted; 47,146 points over 79.318 d, white noise 19310 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 2.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6656596 d | 4044 | 1.36 | 9.313 | 100 | threshold |
| 0.5325988 d | 2975 | 1.84 | 8.936 | 125 | threshold (secondary eclipse at phase 0.745, 86% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 0.7988925 d | 3152 | 1.85 | 7.691 | 83 | threshold |
| 0.93235 d | 4328 | 1 | 7.21 | 74 | threshold |
| 1.464356 d | 3464 | 2.25 | 7.101 | 45 | threshold |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1198 b subtracted; 64,545 points over 1459.45 d, white noise 298.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.807732 d | 73.49 | 0.471 | 5.715 | 0 |  (0 transits with data) |
| 5.2671 d | 101.9 | 0.672 | 5.544 | 0 |  (0 transits with data) |
| 83.42975 d | 140.1 | 4.88 | 5.517 | 18 | candidate |
| 1.845563 d | 74.11 | 0.404 | 5.297 | 0 |  (0 transits with data) |
| 1.976475 d | 60.59 | 0.624 | 5.199 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

