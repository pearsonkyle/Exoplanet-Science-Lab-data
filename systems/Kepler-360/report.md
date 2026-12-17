# Kepler-360

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158213532 | 2 | 2 min | 34,833 | 2460507 to 2460559 |
| Kepler | kplr008612275 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-360 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| Kepler | 408 | folded (SNR 17.9) | — | 0.01356 +0.00050 −0.00052 | 88.37 +1.03 −0.89 | 0.284 +0.155 −0.174 | 10.13 +0.36 −0.34 | 2.410 +0.086 −0.127 | 184 +14 −14 | ok, 322 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 439 transits folded at one period: T0 2455695.07420 ± 0.00205, P 3.2897222 ± 0.000016 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-360 b folded, Kepler](figures/Kepler-360_b_kepler_fold.svg)

## Kepler-360 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 16.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 202 transits folded at one period: T0 2455695.45689 ± 0.00118, P 7.1864199 ± 0.0000202 d, 345 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-360 b, Kepler-360 c subtracted; 34,666 points over 52.6507 d, white noise 20440 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.645469 d | 8273 | 0.684 | 5.34 | 12 | candidate |
| 10.2001 d | 7538 | 1.64 | 4.94 | 5 | candidate |
| 12.37604 d | 5460 | 4.84 | 4.93 | 4 | candidate |
| 2.092406 d | 5176 | 0.791 | 4.821 | 22 | candidate |
| 2.551606 d | 4632 | 1.2 | 4.669 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-360 b, Kepler-360 c subtracted; 64,532 points over 1459.45 d, white noise 287.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.900856 d | 132.5 | 7.49 | 10.52 | 137 | threshold (inconsistent depths: χ²/dof 3.5) |
| 1.965469 d | 44.22 | 11.1 | 9.566 | 695 | threshold (inconsistent depths: χ²/dof 3.0) |
| 0.7610192 d | 30.78 | 6.32 | 8.142 | 1770 | threshold (inconsistent depths: χ²/dof 2.6) |
| 0.9901064 d | 27.59 | 9.64 | 7.833 | 1369 | alias (inconsistent depths: χ²/dof 2.7) |
| 1.228869 d | 33.73 | 7.98 | 7.821 | 1100 | threshold (inconsistent depths: χ²/dof 2.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

