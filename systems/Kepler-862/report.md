# Kepler-862

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273379660 | 5 | 2 min | 87,346 | 2459420 to 2460559 |
| Kepler | kplr009726659 | 11 | 29 min | 41,904 | 2455185 to 2456424 |

## Kepler-862 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 279 | folded (SNR 32.7) | — | 0.02064 +0.00077 −0.00067 | 88.41 +1.02 −1.09 | 0.290 +0.170 −0.185 | 10.32 +0.55 −0.61 | 2.246 +0.116 −0.065 | 426 +32 −27 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455803.92420 ± 0.00189, P 3.1486548 ± 0.0000166 d, 460 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-862 b folded, Kepler](figures/Kepler-862_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-862 b subtracted; 86,958 points over 1139.21 d, white noise 52620 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5925268 d | 10710 | 5.71 | 21.1 | 211 | threshold (inconsistent depths: χ²/dof 2.7) |
| 1.186924 d | 10860 | 5.71 | 15.16 | 107 | alias (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.501, 98% of the transit's depth (SNR 14.7): a companion that bright is a star (eclipsing binary)) |
| 2.377644 d | 12720 | 5.4 | 12.14 | 52 | alias (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.741, 83% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 1.77752 d | 11830 | 4.65 | 11.63 | 69 | alias (inconsistent depths: χ²/dof 2.4; secondary eclipse at phase 0.345, 102% of the transit's depth (SNR 12.0): a companion that bright is a star (eclipsing binary)) |
| 4.154309 d | 13590 | 5.49 | 9.942 | 31 | threshold (one transit deviates (epoch 274, 5.6σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.853, 84% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-862 b subtracted; 41,777 points over 1238.54 d, white noise 421.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.0583 d | 243.5 | 1.64 | 6.365 | 47 | candidate |
| 47.5995 d | 318.9 | 2.49 | 6.012 | 16 | candidate |
| 66.14188 d | 346 | 3.22 | 5.961 | 10 | candidate |
| 9.029493 d | 175.3 | 1.39 | 5.905 | 74 | alias |
| 46.7501 d | 547.6 | 0.786 | 5.879 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

