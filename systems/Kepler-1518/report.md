# Kepler-1518

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239289191 | 9 | 30 min, 10 min, 2 min | 85,141 | 2458683 to 2460559 |
| Kepler | kplr008780959 | 18 | 29 min | 65,268 | 2454954 to 2456424 |

## Kepler-1518 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | part by part | — | 0.08053 +0.00006 −0.00000 | 89.48 +0.36 −0.05 | 0.055 +0.003 −0.039 | 5.95 +0.08 −0.11 | 7.305 +0.123 −0.111 | 6484 +10 −1 | ok, not converged, 43 windows |
| Kepler | 264 | part by part | — | 0.04454 +0.00004 −0.00010 | 89.30 +0.33 −0.11 | 0.071 +0.011 −0.034 | 5.88 +0.03 −0.01 | 7.120 +0.021 −0.021 | 1984 +3 −9 | ok, not converged, 257 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458695.01106 ± null, P 5.2346008 ± 0.0000152 d, 260 ppm in the fold.

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2455046.52494 ± null, P 5.2345769 ± 0.0000123 d, 197 ppm in the fold.

TESS fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

TESS fit: rprs sits at the edge of its prior.

Kepler fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1518 b folded, TESS](figures/Kepler-1518_b_tess_fold.svg)

![Kepler-1518 b folded, Kepler](figures/Kepler-1518_b_kepler_fold.svg)

## Kepler-1518 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 141 | folded (SNR 12.2) | — | 0.02055 +0.00009 −0.00006 | 85.85 +0.38 −0.33 | 0.807 +0.024 −0.028 | 11.15 +0.84 −0.59 | 4.115 +0.233 −0.229 | 422 +4 −3 | ok, 140 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 152 transits folded at one period: T0 2455688.05503 ± 0.00347, P 9.6309978 ± 0.0000787 d, 227 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1518 c folded, Kepler](figures/Kepler-1518_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1518 b, Kepler-1518 c subtracted; 84,606 points over 1875.84 d, white noise 5036 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.234607 d | 10830 | 5.59 | 67.52 | 46 | residue (inconsistent depths: χ²/dof 21.2; secondary eclipse at phase 0.482, 1572 ppm (SNR 10.0): the planet's dayside, or an eclipsing binary) |
| 2.617269 d | 5320 | 7.42 | 57.3 | 89 | residue (inconsistent depths: χ²/dof 34.3; odd/even depths differ by 38.7σ; odd/even depths differ by 38.7σ (8993 and 1800 ppm): an eclipsing binary at 5.2345 d?) |
| 10.46922 d | 10630 | 5.5 | 48.94 | 25 | residue (inconsistent depths: χ²/dof 25.7; secondary eclipse at phase 0.500, 106% of the transit's depth (SNR 46.3): a companion that bright is a star (eclipsing binary)) |
| 15.70383 d | 11500 | 5.82 | 47.17 | 18 | residue (inconsistent depths: χ²/dof 19.8; secondary eclipse at phase 0.667, 95% of the transit's depth (SNR 39.7): a companion that bright is a star (eclipsing binary)) |
| 7.851994 d | 6896 | 7.23 | 42.17 | 28 | residue (inconsistent depths: χ²/dof 36.8; odd/even depths differ by 23.6σ; odd/even depths differ by 23.7σ (2127 and 10048 ppm): an eclipsing binary at 15.7040 d?; secondary eclipse at phase 0.339, 68% of the transit's depth (SNR 29.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1518 b, Kepler-1518 c subtracted; 65,012 points over 1470.42 d, white noise 170.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.234594 d | 2519 | 6.46 | 197.6 | 256 | residue (inconsistent depths: χ²/dof 66.2; secondary eclipse at phase 0.489, 24% of the transit's depth (SNR 49.2): a companion that bright is a star (eclipsing binary)) |
| 2.617301 d | 1515 | 6.98 | 171.6 | 519 | residue (inconsistent depths: χ²/dof 96.7; odd/even depths differ by 99.7σ; odd/even depths differ by 99.8σ (654 and 2416 ppm): an eclipsing binary at 5.2346 d?) |
| 10.46913 d | 2579 | 6.34 | 145.1 | 133 | residue (inconsistent depths: χ²/dof 68.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (2636 and 2526 ppm): an eclipsing binary at 20.9383 d?; secondary eclipse at phase 0.501, 97% of the transit's depth (SNR 136.2): a companion that bright is a star (eclipsing binary)) |
| 15.70376 d | 2667 | 6.11 | 122.1 | 88 | residue (inconsistent depths: χ²/dof 69.1; odd/even transits offset by -5.7 min (3.0σ): an eccentric eclipsing binary at 31.4075 d?; secondary eclipse at phase 0.333, 100% of the transit's depth (SNR 119.3): a companion that bright is a star (eclipsing binary)) |
| 1.308642 d | 774.9 | 5.6 | 121.3 | 1037 | residue (inconsistent depths: χ²/dof 72.9; odd/even depths differ by 126.0σ; odd/even depths differ by 125.9σ (1584 and -22 ppm): an eclipsing binary at 2.6173 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
