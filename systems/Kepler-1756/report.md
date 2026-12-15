# Kepler-1756

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005542466 | 16 | 29 min, 59 s | 313,649 | 2455003 to 2456424 |

## Kepler-1756 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 410 | folded (SNR 14.5) | — | 0.01554 +0.00125 −0.00117 | 86.72 +1.65 −1.07 | 0.491 +0.136 −0.242 | 8.51 +0.47 −0.46 | 1.877 +0.160 −0.155 | 241 +40 −35 | ok, 80 windows |

Kepler: too shallow to time transit by transit; all 447 transits folded at one period: T0 2455712.90125 ± 0.00145, P 2.3557483 ± 0.00000833 d, 218 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1756 b folded, Kepler](figures/Kepler-1756_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1756 b subtracted; 312,942 points over 1421.19 d, white noise 501.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Listed: 12.89015 d (427.9 ppm, SNR 17.3, 77 transits); 4.746635 d (211.6 ppm, SNR 11.2, 203 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.89015 d | 427.9 | 3.23 | 17.3 | 77 | threshold |
| 25.77982 d | 488.9 | 2.79 | 13.02 | 39 | alias (secondary eclipse at phase 0.500, 83% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 6.445103 d | 220.3 | 2.98 | 12.02 | 151 | alias (inconsistent depths: χ²/dof 2.2; odd/even depths differ by 12.2σ; odd/even depths differ by 11.8σ (12 and 445 ppm): an eclipsing binary at 12.8902 d?) |
| 38.66996 d | 447.4 | 3.92 | 11.82 | 27 | alias (secondary eclipse at phase 0.667, 79% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 4.746635 d | 211.6 | 2.12 | 11.2 | 203 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

