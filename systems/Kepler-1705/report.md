# Kepler-1705

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 185335907 | 2 | 2 min | 35,928 | 2460507 to 2460559 |
| Kepler | kplr008397947 | 14 | 29 min | 54,971 | 2455185 to 2456424 |

## Kepler-1705 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.98) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | not recovered (fold SNR 4.7) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.7; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-1705 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 101 | not recovered (fold SNR 3.18) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.18; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1705 b, Kepler-1705 c subtracted; 35,767 points over 52.6543 d, white noise 57520 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.75615 d | 17290 | 1.4 | 5.222 | 9 | candidate |
| 10.11171 d | 10580 | 5.15 | 5.01 | 5 | candidate |
| 8.462318 d | 22410 | 1.03 | 4.932 | 6 | residue |
| 2.589779 d | 6939 | 3.01 | 4.878 | 21 | alias |
| 1.920948 d | 13020 | 0.681 | 4.866 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1705 b, Kepler-1705 c subtracted; 54,802 points over 1238.54 d, white noise 690.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.380812 d | 156.7 | 3.31 | 9.702 | 340 | threshold |
| 6.761554 d | 180.3 | 3 | 7.547 | 171 | residue |
| 39.09354 d | 324.5 | 5.38 | 7.442 | 28 | threshold |
| 1.690426 d | 80.71 | 3.09 | 6.796 | 672 | alias (odd/even depths differ by 6.8σ; odd/even depths differ by 6.7σ (2 and 160 ppm): an eclipsing binary at 3.3809 d?) |
| 10.14245 d | 189.1 | 2.91 | 6.331 | 112 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

