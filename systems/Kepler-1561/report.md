# Kepler-1561

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272716728 | 4 | 2 min | 74,624 | 2460313 to 2460559 |
| Kepler | kplr007838675 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1561 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 103 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 1331 | folded (SNR 8.77) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1421 transits folded at one period: T0 2455694.23162 ± 0.00169, P 1.0052013 ± 0.00000404 d, 80.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1561 b subtracted; 74,312 points over 246.344 d, white noise 21070 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.66427 d | 5854 | 2.64 | 6.197 | 9 | candidate |
| 1.345915 d | 1562 | 3.98 | 5.914 | 80 | candidate |
| 12.55146 d | 4967 | 3.32 | 5.755 | 9 | alias |
| 2.195495 d | 1941 | 3.73 | 5.226 | 46 | candidate |
| 1.016144 d | 1165 | 4.12 | 5.176 | 105 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1561 b subtracted; 64,537 points over 1459.45 d, white noise 267.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.200519 d | 273.6 | 12.4 | 21.34 | 1135 | threshold |
| 0.8645556 d | 259.9 | 8.69 | 20.05 | 1563 | threshold (inconsistent depths: χ²/dof 1.2) |
| 2.400976 d | 280.5 | 12.1 | 15.25 | 565 | alias (secondary eclipse at phase 0.524, 94% of the transit's depth (SNR 14.4): a companion that bright is a star (eclipsing binary)) |
| 1.729109 d | 262.6 | 8.41 | 14.11 | 782 | alias (one transit deviates (epoch 287, -6.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.507, 101% of the transit's depth (SNR 14.2): a companion that bright is a star (eclipsing binary)) |
| 3.601513 d | 278 | 12.7 | 12.69 | 381 | alias (secondary eclipse at phase 0.317, 98% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

