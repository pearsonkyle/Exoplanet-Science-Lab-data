# CoRoT-3

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 392353449 | 2 | 2 min | 24,209 | 2459770 to 2460533 |

## CoRoT-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 7.02) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.02; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-3 b subtracted; 24,042 points over 763.235 d, white noise 7256 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 3.57. Listed: 0.6193477 d (5297 ppm, SNR 17.39, 55 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6193477 d | 5297 | 4.2 | 17.39 | 55 | threshold (one transit deviates (epoch 40, -5.0σ; another planet's transit or a gap's edge?)) |
| 1.238681 d | 5857 | 4.21 | 13.88 | 29 | alias (secondary eclipse at phase 0.495, 77% of the transit's depth (SNR 10.3): a companion that bright is a star (eclipsing binary)) |
| 2.477366 d | 6575 | 3.76 | 11.11 | 15 | alias (secondary eclipse at phase 0.496, 84% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 1.856473 d | 5651 | 4.39 | 10.76 | 20 | alias (secondary eclipse at phase 0.345, 88% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 3.096665 d | 5919 | 4.08 | 9.539 | 13 | unstable (secondary eclipse at phase 0.393, 100% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

