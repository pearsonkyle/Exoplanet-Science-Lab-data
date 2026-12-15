# Kepler-1576

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121865123 | 9 | 30 min, 2 min, 10 min | 117,454 | 2458683 to 2460533 |
| Kepler | kplr005177859 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1576 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1576 b subtracted; 116,919 points over 1849.77 d, white noise 5906 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.25431 d | 3435 | 6.51 | 10.46 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 75.91545 d | 3112 | 4.65 | 10.12 | 5 | alias (single event: one transit carries 53% of the SNR²) |
| 79.57171 d | 3618 | 6.51 | 9.993 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 72.94319 d | 3338 | 5.92 | 9.807 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 0.9989456 d | 440.5 | 4.45 | 9.696 | 229 | candidate (inconsistent depths: χ²/dof 2.3) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1576 b subtracted; 64,944 points over 1470.42 d, white noise 121.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.580335 d | 83.01 | 21.9 | 14.68 | 388 | threshold (inconsistent depths: χ²/dof 4.2) |
| 7.161357 d | 104.4 | 16.6 | 11.32 | 193 | alias (inconsistent depths: χ²/dof 3.7; odd/even transits offset by 374.2 min (3.5σ): an eccentric eclipsing binary at 14.3227 d?; secondary eclipse at phase 0.467, 70% of the transit's depth (SNR 8.0): a companion that bright is a star (eclipsing binary)) |
| 92.88731 d | 595.7 | 7.56 | 10.26 | 11 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 23.7) |
| 7.034876 d | 104.6 | 11.2 | 9.377 | 193 | residue (inconsistent depths: χ²/dof 4.0) |
| 10.77357 d | 123.4 | 11.5 | 9.115 | 127 | alias (inconsistent depths: χ²/dof 3.8; secondary eclipse at phase 0.660, 77% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

