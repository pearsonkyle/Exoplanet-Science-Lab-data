# Kepler-1934

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122680921 | 8 | 30 min, 2 min, 10 min | 98,822 | 2458683 to 2460533 |
| Kepler | kplr001718958 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-1934 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 139 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 950 | folded (SNR 14.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1017 transits folded at one period: T0 2455688.57850 ± 0.00124, P 1.4197615 ± 0.00000415 d, 47.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1934 b subtracted; 98,381 points over 1849.75 d, white noise 4005 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.73456 d | 89500 | 0.29 | 55.3 | 1 | residue (1 transit with data) |
| 64.62097 d | 85940 | 0.29 | 54 | 1 | residue (1 transit with data) |
| 96.46096 d | 86320 | 0.29 | 54 | 1 | residue (1 transit with data) |
| 98.23554 d | 84230 | 0.29 | 52.52 | 1 | residue (1 transit with data) |
| 86.55634 d | 75690 | 0.29 | 50.65 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1934 b subtracted; 64,998 points over 1470.42 d, white noise 113.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.671393 d | 15.64 | 14.5 | 7.544 | 829 | threshold (inconsistent depths: χ²/dof 1.6) |
| 44.69282 d | 132.1 | 4.32 | 7.349 | 28 | threshold (inconsistent depths: χ²/dof 6.5) |
| 97.1665 d | 166.7 | 6.11 | 6.986 | 13 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 11.2) |
| 1.233724 d | 13.07 | 12.1 | 6.696 | 1111 | candidate (inconsistent depths: χ²/dof 1.4) |
| 0.6613455 d | 10.67 | 4.27 | 5.059 | 2048 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

