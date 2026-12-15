# Kepler-1684

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009654468 | 10 | 29 min | 38,669 | 2455277 to 2456424 |

## Kepler-1684 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 17 | folded (SNR 15.2) | — | 0.02625 +0.00113 −0.00110 | 89.77 +0.14 −0.12 | 0.315 +0.143 −0.184 | 76.49 +3.27 −3.66 | 4.613 +0.170 −0.141 | 689 +61 −56 | ok, 17 windows |

Kepler: too shallow to time transit by transit; all 20 transits folded at one period: T0 2455838.00951 ± 0.00399, P 47.7050775 ± 0.000575 d, 733 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1684 b folded, Kepler](figures/Kepler-1684_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1684 b subtracted; 38,522 points over 1147.45 d, white noise 535.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.07398 d | 1042 | 0.882 | 8.24 | 0 | threshold (0 transits with data) |
| 34.53748 d | 585.1 | 1.18 | 7.286 | 7 | alias (odd/even depths differ by 3.7σ (870 and 266 ppm): an eclipsing binary at 69.0750 d?) |
| 26.14633 d | 628.7 | 0.714 | 6.834 | 0 |  (0 transits with data) |
| 95.05245 d | 846.1 | 1.3 | 6.829 | 6 | alias (odd/even depths differ by 4.3σ (1410 and 338 ppm): an eclipsing binary at 190.1049 d?) |
| 36.59827 d | 627.9 | 1.02 | 6.822 | 3 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

