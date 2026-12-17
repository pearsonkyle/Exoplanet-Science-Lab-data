# Kepler-1906

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138366224 | 3 | 2 min | 55,336 | 2460313 to 2460559 |
| Kepler | kplr003756264 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1906 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 147 | folded (SNR 16.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 161 transits folded at one period: T0 2455691.40898 ± 0.00124, P 7.3627169 ± 0.0000216 d, 367 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1906 b subtracted; 55,107 points over 246.345 d, white noise 32570 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.47. Listed: 0.6181119 d (9934 ppm, SNR 12.08, 127 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6181119 d | 9934 | 1.42 | 12.08 | 127 | threshold (secondary eclipse at phase 0.335, 95% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 0.8241609 d | 10620 | 1.56 | 11.45 | 93 | threshold (secondary eclipse at phase 0.514, 80% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 1.030206 d | 10470 | 1.55 | 10.14 | 75 | threshold (secondary eclipse at phase 0.594, 91% of the transit's depth (SNR 9.2): a companion that bright is a star (eclipsing binary)) |
| 1.236239 d | 10930 | 1.64 | 9.788 | 63 | alias (secondary eclipse at phase 0.671, 88% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 50.33986 d | 21120 | 4.3 | 9.301 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1906 b subtracted; 51,660 points over 1459.45 d, white noise 407.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.91785 d | 327.8 | 1.84 | 5.663 | 15 | candidate |
| 2.409432 d | 89.34 | 0.855 | 5.453 | 0 |  (0 transits with data) |
| 5.939672 d | 133 | 0.944 | 5.449 | 0 |  (0 transits with data) |
| 5.254682 d | 113.3 | 1.11 | 5.336 | 54 | candidate |
| 2.160503 d | 114.6 | 0.448 | 5.294 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

