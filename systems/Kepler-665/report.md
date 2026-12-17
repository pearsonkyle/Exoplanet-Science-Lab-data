# Kepler-665

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27988995 | 6 | 2 min | 104,549 | 2459420 to 2460584 |
| Kepler | kplr010987985 | 13 | 29 min | 47,625 | 2454965 to 2456424 |

## Kepler-665 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | folded (SNR 30.2) | — | 0.02941 +0.00068 −0.00073 | 89.25 +0.16 −0.13 | 0.470 +0.062 −0.087 | 36.00 +1.40 −1.38 | 3.116 +0.047 −0.042 | 865 +41 −42 | ok, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455697.92454 ± 0.00266, P 16.0131169 ± 0.000101 d, 842 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-665 b folded, Kepler](figures/Kepler-665_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-665 b subtracted; 104,147 points over 1164.34 d, white noise 29150 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6946127 d | 5099 | 0.857 | 10.87 | 210 | threshold (secondary eclipse at phase 0.111, 82% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 0.5402598 d | 4672 | 0.798 | 10.82 | 269 | threshold (secondary eclipse at phase 0.585, 87% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 0.617438 d | 4979 | 0.739 | 10.43 | 236 | threshold (secondary eclipse at phase 0.873, 89% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |
| 0.771791 d | 4574 | 0.97 | 9.844 | 190 | threshold (secondary eclipse at phase 0.393, 85% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 1.080517 d | 5642 | 0.814 | 9.372 | 135 | threshold (secondary eclipse at phase 0.717, 78% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-665 b subtracted; 47,463 points over 1459.45 d, white noise 496.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.64909 d | 515.4 | 0.809 | 6.528 | 0 |  (0 transits with data) |
| 61.4055 d | 611.8 | 1 | 6.479 | 1 |  (1 transit with data) |
| 52.66661 d | 491 | 1.26 | 6.134 | 10 | candidate (one transit deviates (epoch 12, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (255 and 778 ppm): an eclipsing binary at 105.3332 d?) |
| 44.72961 d | 432.3 | 1.29 | 5.847 | 18 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 2, 5.8σ; another planet's transit or a gap's edge?)) |
| 57.22038 d | 261.9 | 4.41 | 5.842 | 18 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 11, 10.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

