# Kepler-929

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006310636 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-929 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1458 | folded (SNR 22.7) | — | 0.00943 +0.00032 −0.00031 | 77.06 +3.59 −3.04 | 0.541 +0.087 −0.126 | 2.42 +0.14 −0.14 | 2.594 +0.087 −0.061 | 89 +6 −6 | ok, 1360 windows |

Kepler: too shallow to time transit by transit; all 1554 transits folded at one period: T0 2455694.48786 ± 0.00231, P 0.9210315 ± 0.00000505 d, 79.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-929 b folded, Kepler](figures/Kepler-929_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-929 b subtracted; 64,596 points over 1459.45 d, white noise 272.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.18071 d | 102.5 | 1.49 | 5.737 | 96 | candidate |
| 9.365291 d | 86.94 | 1.3 | 5.531 | 91 | alias |
| 4.607026 d | 81.75 | 0.768 | 5.505 | 0 |  (0 transits with data) |
| 6.877598 d | 81.89 | 1.04 | 5.353 | 27 | candidate |
| 1.473787 d | 52.2 | 0.488 | 5.036 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

