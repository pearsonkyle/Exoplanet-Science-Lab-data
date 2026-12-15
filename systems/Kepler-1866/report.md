# Kepler-1866

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158213683 | 8 | 2 min | 141,942 | 2459391 to 2460559 |
| Kepler | kplr008547429 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1866 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 16) | — | 0.01095 +0.00044 −0.00041 | 89.06 +0.59 −0.57 | 0.299 +0.173 −0.183 | 18.22 +0.67 −0.71 | 4.718 +0.146 −0.283 | 120 +10 −9 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455696.55364 ± 0.0035, P 11.6602134 ± 0.0000969 d, 129 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1866 b folded, Kepler](figures/Kepler-1866_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1866 b subtracted; 141,384 points over 1168.55 d, white noise 14560 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.83. Listed: 0.574667 d (10480 ppm, SNR 35.04, 348 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.574667 d | 10480 | 4.56 | 35.04 | 348 | threshold (inconsistent depths: χ²/dof 1.7) |
| 1.149323 d | 10900 | 4.29 | 24.77 | 172 | alias (inconsistent depths: χ²/dof 1.8; secondary eclipse at phase 0.492, 97% of the transit's depth (SNR 24.1): a companion that bright is a star (eclipsing binary)) |
| 1.723988 d | 10300 | 4.89 | 21.14 | 119 | alias (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.335, 97% of the transit's depth (SNR 20.0): a companion that bright is a star (eclipsing binary)) |
| 2.298653 d | 10510 | 4.95 | 18.55 | 86 | alias (inconsistent depths: χ²/dof 2.1; secondary eclipse at phase 0.493, 92% of the transit's depth (SNR 17.0): a companion that bright is a star (eclipsing binary)) |
| 2.873297 d | 10400 | 4.49 | 15.48 | 71 | threshold (secondary eclipse at phase 0.597, 104% of the transit's depth (SNR 15.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1866 b subtracted; 64,581 points over 1459.45 d, white noise 217.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6468806 d | 32.79 | 0.395 | 5.377 | 0 |  (0 transits with data) |
| 6.105205 d | 69.56 | 0.82 | 5.357 | 0 |  (0 transits with data) |
| 1.350303 d | 35.97 | 0.637 | 5.206 | 0 |  (0 transits with data) |
| 1.899742 d | 41.3 | 0.657 | 5.141 | 0 |  (0 transits with data) |
| 2.587517 d | 50.79 | 0.558 | 4.991 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

