# Kepler-1915

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008331612 | 11 | 29 min | 42,254 | 2455277 to 2456424 |

## Kepler-1915 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 68 | folded (SNR 11.2) | — | 0.02459 +0.00123 −0.00129 | 88.49 +0.40 −0.33 | 0.615 +0.080 −0.123 | 23.28 +2.00 −1.75 | 3.717 +0.182 −0.142 | 605 +62 −62 | ok, 67 windows |

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455852.77662 ± 0.00352, P 13.8354736 ± 0.000147 d, 526 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1915 b folded, Kepler](figures/Kepler-1915_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1915 b subtracted; 42,117 points over 1147.45 d, white noise 866.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Listed: 0.8477431 d (427.4 ppm, SNR 25.96, 1028 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8477431 d | 427.4 | 2.43 | 25.96 | 1028 | threshold (inconsistent depths: χ²/dof 1.2; secondary eclipse at phase 0.498, 96% of the transit's depth (SNR 24.8): a companion that bright is a star (eclipsing binary)) |
| 0.6358138 d | 344.2 | 1.97 | 21.09 | 1366 | threshold (odd/even depths differ by 7.8σ; odd/even depths differ by 7.8σ (219 and 473 ppm): an eclipsing binary at 1.2716 d?; secondary eclipse at phase 0.666, 92% of the transit's depth (SNR 19.5): a companion that bright is a star (eclipsing binary)) |
| 1.271618 d | 459.7 | 2.13 | 20.92 | 685 | threshold (one transit deviates (epoch 536, -5.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.337, 98% of the transit's depth (SNR 20.4): a companion that bright is a star (eclipsing binary)) |
| 1.695482 d | 438.4 | 2.47 | 19.02 | 512 | alias (secondary eclipse at phase 0.253, 91% of the transit's depth (SNR 17.3): a companion that bright is a star (eclipsing binary)) |
| 2.119384 d | 472.4 | 2.25 | 17.21 | 407 | threshold (secondary eclipse at phase 0.199, 94% of the transit's depth (SNR 16.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
