# Kepler-912

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170251516 | 2 | 2 min | 36,546 | 2460507 to 2460559 |
| Kepler | kplr006387542 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-912 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 450 | folded (SNR 39.9) | — | 0.01921 +0.00057 −0.00056 | 83.44 +2.78 −2.32 | 0.472 +0.117 −0.182 | 4.12 +0.32 −0.31 | 4.297 +0.098 −0.084 | 369 +22 −21 | ok, 445 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 482 transits folded at one period: T0 2455804.68358 ± 0.0036, P 2.5347643 ± 0.0000256 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-912 b folded, Kepler](figures/Kepler-912_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-912 b subtracted; 36,397 points over 52.654 d, white noise 56180 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.628457 d | 17470 | 2.01 | 5.964 | 8 | candidate |
| 1.892578 d | 18920 | 0.428 | 5.741 | 27 | alias |
| 4.425511 d | 8498 | 4.69 | 5.653 | 12 | candidate |
| 1.016233 d | 16880 | 0.273 | 5.489 | 48 | alias |
| 1.476354 d | 4074 | 6.21 | 5.345 | 36 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-912 b subtracted; 54,804 points over 1238.54 d, white noise 476.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.63231 d | 156.3 | 3.29 | 5.464 | 52 | candidate |
| 2.403288 d | 116.3 | 0.609 | 5.281 | 0 |  (0 transits with data) |
| 0.7182618 d | 77.36 | 0.373 | 4.972 | 0 |  (0 transits with data) |
| 4.881965 d | 85.18 | 1.98 | 4.857 | 230 | candidate |
| 2.245389 d | 99.57 | 0.647 | 4.797 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

