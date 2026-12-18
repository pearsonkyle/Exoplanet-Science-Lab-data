# Kepler-1392

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158837572 | 2 | 2 min | 30,300 | 2460480 to 2460559 |
| Kepler | kplr009642292 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1392 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 13.5 | 0.25176 +0.16288 −0.15749 | 85.69 +1.52 −1.66 | 2.197 +0.842 −0.745 | 28.84 +3.32 −2.65 | 0.000 +0.000 −0.000 | 63385 +108541 −54496 | ok, 2 windows |
| Kepler | 78 | folded (SNR 15.5) | — | 0.01890 +0.00060 −0.00058 | 89.62 +0.26 −0.35 | 0.179 +0.158 −0.121 | 26.91 +0.83 −1.10 | 4.279 +0.101 −0.087 | 357 +23 −21 | ok, 78 windows |

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455809.49340 ± 0.00371, P 15.1408982 ± 0.000157 d, 345 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

**Velocities:** no velocities.

![Kepler-1392 b folded, TESS](figures/Kepler-1392_b_tess_fold.svg)

![Kepler-1392 b folded, Kepler](figures/Kepler-1392_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1392 b subtracted; 30,121 points over 79.318 d, white noise 43150 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 2.31. Listed: 0.518571 d (26750 ppm, SNR 12.36, 83 transits); 1.03701 d (26480 ppm, SNR 8.974, 41 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.518571 d | 26750 | 1.42 | 12.36 | 83 | threshold (secondary eclipse at phase 0.667, 98% of the transit's depth (SNR 12.0): a companion that bright is a star (eclipsing binary)) |
| 0.6914051 d | 26290 | 1.56 | 10.96 | 63 | threshold (secondary eclipse at phase 0.485, 94% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 0.8641654 d | 29510 | 1.22 | 9.934 | 49 | threshold (secondary eclipse at phase 0.401, 98% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |
| 1.03701 d | 26480 | 1.53 | 8.974 | 41 | threshold (secondary eclipse at phase 0.667, 100% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 1.209789 d | 29320 | 1.36 | 8.565 | 35 | threshold (secondary eclipse at phase 0.288, 96% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1392 b subtracted; 54,794 points over 1238.54 d, white noise 525.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5185213 d | 93.57 | 1.55 | 13.36 | 2112 | threshold (secondary eclipse at phase 0.642, 93% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 0.6913662 d | 112.2 | 1.33 | 12.84 | 1090 | threshold (secondary eclipse at phase 0.520, 79% of the transit's depth (SNR 10.1): a companion that bright is a star (eclipsing binary)) |
| 0.8642144 d | 129 | 0.938 | 11.13 | 0 | threshold (0 transits with data) |
| 1.037057 d | 116.5 | 1.25 | 10.56 | 568 | threshold (secondary eclipse at phase 0.660, 85% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 1.209888 d | 116.9 | 1.25 | 9.834 | 496 | threshold (secondary eclipse at phase 0.424, 90% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

