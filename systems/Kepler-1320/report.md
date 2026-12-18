# Kepler-1320

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005175986 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1320 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1486 | folded (SNR 34.2) | — | 0.02005 +0.00074 −0.00074 | 85.31 +1.62 −1.22 | 0.453 +0.096 −0.148 | 5.52 +0.24 −0.24 | 1.110 +0.044 −0.045 | 402 +30 −29 | ok, 1462 windows |

Kepler: too shallow to time transit by transit; all 1607 transits folded at one period: T0 2455713.61716 ± 0.00094, P 0.8683869 ± 0.00000199 d, 389 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1320 b folded, Kepler](figures/Kepler-1320_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1320 b subtracted; 62,971 points over 1421.2 d, white noise 571.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9460051 d | 77.42 | 6.52 | 13.99 | 1387 | threshold (inconsistent depths: χ²/dof 1.4) |
| 0.8024222 d | 55.61 | 7.31 | 11.6 | 1637 | unstable (inconsistent depths: χ²/dof 1.2) |
| 1.891911 d | 81.91 | 6.36 | 10.33 | 693 | alias (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.490, 82% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 2.837881 d | 90.41 | 6.17 | 9.098 | 457 | alias (secondary eclipse at phase 0.679, 86% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 1.604909 d | 61.26 | 7.13 | 8.886 | 814 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

