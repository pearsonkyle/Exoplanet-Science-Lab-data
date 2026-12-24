# Kepler-413

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298969838 | 15 | 2 min | 240,202 | 2458683 to 2460584 |
| Kepler | kplr012351927 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-413 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 10.7) | — | 0.40436 +0.21755 −0.14490 | 89.14 +0.11 −0.17 | 1.246 +0.242 −0.168 | 83.30 +1.10 −1.07 | 3.964 +0.191 −0.193 | 163509 +223261 −96188 | ok, 4 windows |
| Kepler | 19 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit; all 11 transits folded at one period: T0 2459602.69404 ± 0.00201, P 66.2816370 ± 0.000242 d, 55800 ppm in the fold.

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler: the catalogue's period ran the transits more than a fifth of an orbit off; the times are counted on a line through the transits found.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-413 b folded, TESS](figures/Kepler-413_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-413 b subtracted; 239,057 points over 1900.98 d, white noise 35270 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Listed: 10.11616 d (52350 ppm, SNR 61.74, 35 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.11616 d | 52350 | 1.77 | 61.74 | 35 | threshold (secondary eclipse at phase 0.495, 9988 ppm (SNR 10.9): the planet's dayside, or an eclipsing binary) |
| 5.058057 d | 28000 | 2.03 | 47.89 | 66 | alias (inconsistent depths: χ²/dof 22.7; odd/even depths differ by 37.5σ; odd/even depths differ by 33.5σ (9508 and 48574 ppm): an eclipsing binary at 10.1161 d?; odd/even transits offset by -65.1 min (13.7σ): an eccentric eclipsing binary at 10.1161 d?) |
| 20.23235 d | 51850 | 1.91 | 44.19 | 17 | alias (secondary eclipse at phase 0.500, 93% of the transit's depth (SNR 42.4): a companion that bright is a star (eclipsing binary)) |
| 30.34835 d | 55780 | 1.7 | 40.3 | 14 | alias (secondary eclipse at phase 0.667, 93% of the transit's depth (SNR 33.1): a companion that bright is a star (eclipsing binary)) |
| 3.372051 d | 18180 | 1.78 | 37.12 | 106 | alias (inconsistent depths: χ²/dof 24.4) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-413 b subtracted; 63,752 points over 1459.45 d, white noise 660.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.01. Listed: 10.11617 d (4880 ppm, SNR 147.9, 133 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.11617 d | 4880 | 1.92 | 147.9 | 133 | threshold (inconsistent depths: χ²/dof 2.4) |
| 5.058061 d | 4081 | 1.87 | 135.8 | 133 | alias (inconsistent depths: χ²/dof 2.1) |
| 20.23227 d | 4916 | 1.91 | 107.3 | 69 | alias (inconsistent depths: χ²/dof 2.5; odd/even transits offset by 3.7 min (8.9σ): an eccentric eclipsing binary at 40.4645 d?; secondary eclipse at phase 0.500, 96% of the transit's depth (SNR 99.3): a companion that bright is a star (eclipsing binary)) |
| 30.34851 d | 5043 | 1.85 | 86.04 | 44 | alias (inconsistent depths: χ²/dof 2.0; secondary eclipse at phase 0.334, 97% of the transit's depth (SNR 85.1): a companion that bright is a star (eclipsing binary)) |
| 3.372047 d | 1705 | 1.78 | 85.54 | 394 | alias (inconsistent depths: χ²/dof 38.1; odd/even depths differ by 3.1σ (1770 and 1647 ppm): an eclipsing binary at 6.7441 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
