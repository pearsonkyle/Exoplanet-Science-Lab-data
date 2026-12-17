# Kepler-1964

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27991150 | 4 | 2 min | 67,563 | 2460368 to 2460584 |

## Kepler-1964 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1964 b subtracted; 67,231 points over 216.641 d, white noise 140900 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.49. Listed: 58.67713 d (485100 ppm, SNR 12.14, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.67713 d | 485100 | 0.579 | 12.14 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (646127 and 309048 ppm): an eclipsing binary at 117.3543 d?) |
| 0.6923786 d | 55990 | 0.4 | 9.732 | 136 | threshold (secondary eclipse at phase 0.685, 78% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 0.5192703 d | 47040 | 0.408 | 9.54 | 181 | threshold (secondary eclipse at phase 0.671, 85% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 0.7356238 d | 52960 | 0.423 | 9.126 | 126 | threshold (secondary eclipse at phase 0.890, 79% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 0.6058328 d | 50130 | 0.365 | 8.995 | 159 | threshold (secondary eclipse at phase 0.146, 92% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

