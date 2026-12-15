# Kepler-1802

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008261920 | 26 | 29 min, 59 s | 678,741 | 2455003 to 2456424 |

## Kepler-1802 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 161 | folded (SNR 9.38) | — | 0.01775 +0.00182 −0.00209 | 88.13 +0.31 −0.23 | 0.733 +0.068 −0.104 | 22.41 +1.06 −1.02 | 1.861 +0.201 −0.191 | 315 +68 −70 | ok, 76 windows |

Kepler: too shallow to time transit by transit; all 171 transits folded at one period: T0 2455712.78675 ± 0.00216, P 7.7250206 ± 0.0000407 d, 299 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1802 b folded, Kepler](figures/Kepler-1802_b_kepler_fold.svg)

## Kepler-1802 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 35 | folded (SNR 12.4) | — | 0.02525 +0.00111 −0.00127 | 89.55 +0.17 −0.12 | 0.471 +0.094 −0.158 | 59.59 +3.28 −3.00 | 3.870 +0.124 −0.122 | 638 +57 −63 | ok, 35 windows |

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455698.37293 ± 0.00332, P 33.1366146 ± 0.000268 d, 591 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1802 c folded, Kepler](figures/Kepler-1802_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1802 b, Kepler-1802 c subtracted; 676,989 points over 1421.2 d, white noise 745.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Listed: 6.693342 d (562.6 ppm, SNR 17.91, 179 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.693342 d | 562.6 | 1.83 | 17.91 | 179 | threshold |
| 13.38669 d | 616.6 | 1.73 | 13.39 | 88 | alias (secondary eclipse at phase 0.499, 84% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 3.346678 d | 282.5 | 1.57 | 11.77 | 352 | alias (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 13.4σ; odd/even depths differ by 12.4σ (9 and 605 ppm): an eclipsing binary at 6.6934 d?) |
| 20.08015 d | 598.7 | 1.82 | 11.18 | 62 | alias (secondary eclipse at phase 0.333, 91% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 2.231099 d | 203.1 | 1.63 | 10.54 | 531 | alias (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

